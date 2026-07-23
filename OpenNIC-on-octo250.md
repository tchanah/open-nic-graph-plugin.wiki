# OpenNIC on octo250 — Multi-FPGA Setup & Testing

Bring-up and testing of the graph plugin on **octo250**, a multi-FPGA host that
differs from the original single-card `uno250` in several important ways. Read
this alongside the [Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide); this
page documents only what's **different** for octo250 and the diagnostics built
for it.

## Machine & topology

| | octo250 | uno250 (original) |
|---|---|---|
| FPGAs | **8× Alveo U250** on one JTAG chain | 1× U250 |
| OS / kernel | Ubuntu 20.04, **kernel 5.4** | Ubuntu 20.04, kernel 5.15 |
| Interconnect | all QSFP ports to a **SONiC switch** (`edgecore250`) | 2 ports **back-to-back** |
| Paths | repos under `/home/fpga/chettige/openNIC/` | `~/research/` |
| Vivado | 2021.1 at `/tools/Xilinx/Vivado/2021.1/` | same |

Three cards are programmed (PCIe buses **25 / 81 / c1**); each presents 2 PFs →
2 host interfaces (`enp37s0f{0,1}`, `enp129s0f{0,1}`, `enp193s0f{0,1}`). The
other five cards are left on their factory image.

> **Naming:** interfaces use the *decimal* PCIe bus (0x25→37, 0x81→129, 0xc1→193).
> Map any interface to its card with `ethtool -i <if>` (bus-info) or
> `ls /sys/bus/pci/devices/0000:<bus>:00.<pf>/net/`.

---

## Driver — use tag `1.0` + the octo250 patch

The stock `open-nic-driver` **`main` HEAD requires kernel 5.15+** (XDP/page_pool
APIs) and will not compile on 5.4. Use the official release **tag `1.0`** plus the
patch in the plugin repo (`patches/open-nic-driver-octo250.patch`):

```bash
cd ~/…/open-nic-driver
git checkout 1.0
git apply ~/…/open-nic-graph-plugin/patches/open-nic-driver-octo250.patch
make clean && make
sudo insmod onic.ko          # NEVER rmmod (see gotchas) — reboot + insmod instead
```

The patch makes three changes, each with a concrete reason:

1. **RS-FEC disabled.** The SONiC switch runs the ports with **no FEC**
   (`Oper FEC: none`). The stock driver force-enables RS-FEC, so the CMAC RX
   never locks (`BLOCK_LOCK=0`, RX local fault `0xc0`) and the driver then
   *disables* the CMAC → no traffic at all. With FEC off the link locks in ~1 s.
   *(Alternative: enable RS-FEC on the switch instead and keep the driver stock.)*
2. **Patient align retry** (`msleep`) so the driver waits long enough for the
   ~1 s lock instead of its one-shot timeout.
3. **Skip factory cards.** The driver binds PCI id `0x903f`, which is *also* the
   factory image of the 5 unprogrammed cards (they enumerate as "Serial
   controller", class `0x07`). Probing them fails MSI-X (`onic_init_capacity`
   → `-28`) and the half-init **corrupts IRQ state → system soft/hard lockups**.
   The patch returns `-ENODEV` early for non-network-class devices, so the driver
   attaches only to real programmed shells. Confirm with:
   `dmesg | grep -iE "skipping|err = -28"` → 5× "skipping…", zero `-28`.

---

## Programming multiple cards

`test/program_fpga.sh` is multi-card aware. List the 8 JTAG targets, then program
your chosen cards by serial (bitfile path is derived relative to the sibling
`open-nic-shell` repo):

```bash
setup-vivado
cd ~/…/open-nic-graph-plugin/test
./program_fpga.sh --list                                   # show all 8 serials
./program_fpga.sh 213308367035A 21330836700WA 21330836904VA  # program 3 cards (default = graph_v3)
./program_fpga.sh -b <other.bit> <serials…>                # e.g. the default loopback build
sudo reboot                                                # WARM only
```

Each U250 is its own JTAG target; the script opens the named targets explicitly.

---

## Switch config (SONiC) — the ports must be L2, not routed

**Symptom:** links lock, the FPGA transmits cleanly (CMAC `TX_good` increments),
but no frame reaches any other port. **Cause:** on the SONiC switch the ports
default to Layer-3 **`routed`** interfaces, which don't bridge L2 frames — every
frame is dropped (`show interface counters` shows `RX_DRP == RX_OK`). The graph
plugin / reachability traffic is pure L2 (MAC-addressed, untagged), so the ports
must be **L2 switch ports in one common VLAN**:

```bash
# on the SONiC switch
sudo config vlan add 100
sudo config vlan member add -u 100 Ethernet0     # repeat for each FPGA port
# … Ethernet4 Ethernet104 Ethernet108 Ethernet112 Ethernet116
sudo config save -y
```

Untagged/access because the NICs send untagged frames. Verify: `show vlan brief`
lists all ports untagged in VLAN 100; `RX_DRP` stops tracking `RX_OK`. (The
`show interface status` `Vlan` column may read `trunk` rather than `access` — a
display quirk; what matters is untagged membership.)

---

## Diagnostic tools (`test/`)

Built for octo250; all read/write the shell registers via BAR2 (mmap, 32-bit
`ctypes` loads — byte-slicing reads `0xFFFFFFFF`). Pass each card's **master PF**
(function `.0`).

| Tool | Purpose |
|------|---------|
| `cmac_status.py <bdf…>` | Dump per-port CMAC link/FEC status. Want `BLOCK_LOCK=0x000fffff`, `RSFEC_EN=0x0`, `TX_ena/RX_ena=0x1`. (`RX_STATUS` is sticky/latched — trust `BLOCK_LOCK`.) |
| `cmac_reenable.py <bdf> <port> [--nofec\|--fec] [--secs=N]` | Re-arm a CMAC's RX/TX and watch it lock; toggle FEC to categorise a link. |
| `cmac_pktcount.py <bdf…>` | MAC-level TX/RX packet counters (interval, since-TICK). Proves wire-level egress/ingress independent of the host stack. |
| `reachability_sweep.py <if…>` | Any-to-any port reachability matrix. Graph bitstream: decodes `0x88B5`. **`--raw`**: default/pass-through NIC (matches injected frames by srcIP). `--unicast`: learned-unicast instead of broadcast. |

Links take **seconds up to ~1 min** to reach `BLOCK_LOCK` after `insmod` — poll,
don't judge on the first read:

```bash
for n in $(seq 1 24); do
  c=$(sudo ./cmac_status.py 0000:25:00.0 0000:81:00.0 0000:c1:00.0 | grep -c "BLOCK_LOCK=0x000fffff")
  echo "t=$((n*5))s : $c/6 locked"; [ "$c" = 6 ] && break; sleep 5
done
```

---

## Reachability test

Bring the six interfaces up, then run the sweep. **Default/pass-through build:**

```bash
for b in 25 81 c1; do for f in 0 1; do
  i=$(ls /sys/bus/pci/devices/0000:$b:00.$f/net/ 2>/dev/null); [ -n "$i" ] && sudo ip link set "$i" up; done; done
sudo python3 reachability_sweep.py --raw enp37s0f0 enp37s0f1 enp129s0f0 enp129s0f1 enp193s0f0 enp193s0f1
```

**Graph bitstream:** drop `--raw` (the receiver side is `0x88B5` aggregation
frames). A healthy result is a full matrix — every source reaching all five other
ports (`X` off-diagonal) with `tag-matched > 0` in the per-receiver diagnostics.

---

## Bump-in-wire pipeline test (`graph_v4`)

`graph_v4` turns the plugin into a **bump in the wire**: it aggregates CMAC
**port-0 RX** exactly as before, but emits the `0x88B5` result frame out **CMAC
port-1 TX** (network egress) instead of up to the host via QDMA C2H. Three cards
form a source → plugin → sink pipeline over the switch:

| Role | Card / bus | Build | Interface(s) |
|------|-----------|-------|--------------|
| Source (FPGA 1) | A / bus 25 (`enp37`) | default NIC | inject IPv4 on `enp37s0f0` |
| Plugin (FPGA 2) | B / bus 81 (`enp129`) | **`graph_v4`** | ingest `f0`, egress `f1` |
| Sink (FPGA 3)   | C / bus c1 (`enp193`) | default NIC | capture `0x88B5` on `enp193s0f0` |

The egress dst MAC is **hardcoded** in the bitstream (`graph_aggregator.sv`
`ETH_DST_MAC` = `00:0a:35:a8:97:d2`, the sink's receive port).

> **Random-MAC gotcha:** `onic` randomises the low 3 octets of every netdev MAC
> on each load (`onic_main.c`: `get_random_bytes(sa_data + 3, 3)`), so a baked-in
> dst MAC never matches by luck. **Pin the sink port to the baked MAC after every
> driver reload.** (Unpinned still works — the switch floods the unknown unicast
> and `tcpdump` on C sees it — but pinning makes it a clean directed unicast.)

Program **only Card B** with `graph_v4`, warm reboot, `insmod`, then:

```bash
cd ~/…/open-nic-graph-plugin/test
# 1. pin the sink MAC + bring the path up (re-pin after any onic reload)
sudo ip link set enp193s0f0 down
sudo ip link set enp193s0f0 address 00:0a:35:a8:97:d2
for i in enp37s0f0 enp129s0f0 enp129s0f1 enp193s0f0; do sudo ip link set $i up; done
# 2. confirm all path ports locked (BLOCK_LOCK=0x000fffff)
sudo ./cmac_status.py 0000:25:00.0 0000:81:00.0 0000:c1:00.0
# 3. capture at sink C, THEN inject at source A (start the capture first)
sudo timeout 25 tcpdump -i enp193s0f0 -w /tmp/agg_c.pcap 'ether proto 0x88b5' &
sudo ./graph_inject.py -i enp37s0f0 -n 200
# 4. verify
sudo ./graph_verify.py -f /tmp/agg_c.pcap -n 200      # exit 0 = PASS
sudo ./graph_dump.py   -f /tmp/agg_c.pcap -v          # v4, tag=OK, decoded 5-tuples
```

Validated 2026-07-21: 200 injected IPv4 → **200/200 records aggregated in-order,
`drop_count=0`, `version=4`** at the sink (5 frames: 4×45 + a 20-record timeout
tail). A card's `BUILD_STATUS` register (in the `cmac_status.py` header) reads
`0xMMDDHHMM` — Card B showed `0x07201626`, confirming the `graph_v4` bitstream.

> If nothing lands at C, run `cmac_pktcount.py 0000:81:00.0`: **B f0 RX +N** =
> packets reached the plugin ingress; **B f1 TX increments** = it aggregated and
> egressed (isolates the plugin from the B‑f1 → switch → C leg). No netns is
> needed — `graph_inject.py` uses raw L2 `sendp`, so frames physically leave A.

---

## DPDK full-trace throughput (`graph_v4`, 3-card)

Streams the whole **57 GB / 1,073,741,824-packet** trace through the pipeline at rate. DPDK runs
on the **source card only** (A); B aggregates autonomously in hardware, C receives on the stock
kernel driver.

**Toolchain** (cloned under `~/chettige/openNIC/`): DPDK **20.11.9** + Xilinx QDMA PMD
(`dma_ip_drivers@7859957` + the `open-nic-dpdk` patches — **0003** C2H-completion and **0005**
H2C-descriptor are the essential ones) + `pcimem`. **`pktgen` is not needed** — that's only for
the synthetic size sweep; the full-trace path uses `graph_replay`.

**IOMMU stays ON.** octo250 runs AMD-Vi, so `onic_dpdk_reinit.sh` auto-detects an IOMMU and uses
normal IOMMU-backed vfio, only enabling the unsafe no-IOMMU mode on hosts that lack one (uno250).
No `amd_iommu=off`, no reboot. `STUB=1` confirmed the IOMMU is *not* the bottleneck.

> **Bind Card A to vfio BEFORE `insmod onic`.** onic's per-device remove path hits the
> `netif_napi_del` oops, so never unbind it live. Order: run `onic_dpdk_reinit.sh` (binds A to
> vfio) → `insmod onic` (then claims only B and C, since A is already owned).

```bash
cd ~/…/open-nic-graph-plugin/test
export DEVBIND=~/chettige/openNIC/dpdk-stable-20.11.9/usertools/dpdk-devbind.py
export PCIMEM=~/chettige/openNIC/pcimem/pcimem

# one-time: stage the trace UNCOMPRESSED and NUMA-local to the NIC's node
numactl --cpunodebind=0 --membind=0 cp /scratch/data/<trace>.pcap /dev/shm/

# per run: re-learn BOTH MACs, then re-program A's steering (vfio wipes it on every exit)
sudo ping -c 3 -W 1 -I enp129s0f0 169.254.10.2        # plugin ingress MAC
sudo ping -c 3 -W 1 -I enp193s0f0 169.254.20.2        # sink MAC
PF0=0000:25:00.0 PF1=0000:25:00.1 NUMQ=2 HUGEPAGES=4096 ./onic_dpdk_reinit.sh

sudo ./cmac_pktcount.py 0000:81:00.0 >/dev/null       # clear counters
sudo TXONLY=1 NQ=2 ./graph_replay -l 4-7 -a 0000:25:00.0 \
     -d librte_net_qdma.so -- /dev/shm/<trace>.pcap
sudo ./cmac_pktcount.py 0000:81:00.0 ; sudo ./cmac_pktcount.py 0000:c1:00.0
```
lcores = `NQ + 2` (main + reader + NQ workers): `NQ=1`→`-l 4-6`, `2`→`4-7`, `4`→`4-9`.

**Results** (whole trace, NUMA-local, directed unicast):

| `NQ` | Mpps | Elapsed |
|------|------|---------|
| 1 | 24.75 | 43.4 s |
| **2** | **35.43** | **30.3 s** |
| 4 | 34.05 | 31.5 s |

`NQ=2` is the knee: the single reader lcore saturates ~35 Mpps, so extra TX workers only add ring
/atomic contention. `STUB=1` (workers discard refs) returned *29 Mpps* — **slower** than the real
run, because idle workers hammer the shared `g_blk_out` atomic harder; the useful signal is that
removing all TX work produced **no** jump, i.e. the front end is the wall, not TX/DMA/IOMMU.
For comparison, uno250's full-trace replay managed 15.20 Mpps — octo250 is **2.3×** that.
Remaining lever: `mmap` in `reader_main()` to drop the 57 GB `fread` memcpy *and* the block-recycle
atomics.

**Verification** (per run) — the plugin is only ~21 % loaded here, so it never drops:

| Check | Expected |
|---|---|
| B CMAC0 RX | ≈ 1,073,741,82x (whole trace ingested) |
| B CMAC1 TX | ≈ 23,861,0xx frames; `RX ÷ TX = 45.00` ⇒ **drop-free** (drops push it *above* 45) |
| C CMAC0 RX | ≈ B CMAC1 TX (no switch loss) |
| B/C CMAC1 RX | **≈ 0** — anything near 1.07 B means traffic is flooding |
| descriptor parse | `max drop_count = 0` |

`cmac_pktcount.py` counters **clear on read**, so the post-run read *is* that run's count.
`graph_dump.py` **cannot** parse `-s 64` snaplen captures (`frame too short`) — read the 32-byte
descriptor directly (`drop_count`@16, `frame_seq`@20) with a streaming parser. `frame_seq` is
**free-running across runs** (only an FPGA reload resets it), so consecutive runs' maxima should
sum exactly — a neat end-to-end continuity check.

---

## Gotchas / reminders

- **`rmmod onic` oopses** (NULL deref in `netif_napi_del`, a stock 1.0 teardown
  bug on 5.4). Apply driver changes with **warm reboot + single `insmod`**, never
  `rmmod`.
- **Warm reboot only** after JTAG programming (bitfile is retained). A hard reset
  reverts a card to the factory image ("Serial controller" in `lspci`).
- **scapy** prints harmless kerberos/TLS layer-load errors (crypto version) — the
  send/sniff still works. Silence with `logging.getLogger("scapy").setLevel(CRITICAL)`.
- **Ping doesn't work through the graph bitstream** — RX IPv4 is consumed into
  `0x88B5` and ARP is dropped. Use the default/pass-through build for IP/ping.
- **The injected dst MAC must be real *unicast*.** The original `11:22:33:44:55:66` has the
  I/G bit set (`0x11` = `0001 0001`b → multicast), so a switch **floods it to every VLAN port
  by definition** — it can never be learned or directed. Invisible on uno250's back-to-back
  cable; on octo250 it flooded all 1.07 B injected packets everywhere, which *throttled the
  source* (every card shares one host, so C was DMA-ing ~2.1 B stray packets into RAM).
  Fixing it took NQ=1 from 18.15 → 23.42 Mpps. Now `02:00:00:00:00:b0` in both
  `graph_replay.c` (`DST_MAC`) and `graph_common.py` (`INJ_DST_MAC`).
- **Switch FDB entries age out (~5 min).** The plugin's ingress port and the sink port never
  transmit on their own, so their MACs get forgotten and traffic silently reverts to flooding
  mid-campaign. Re-learn both with a `ping -I <if>` immediately before every run; verify after
  with `B/C CMAC1 RX ≈ 0`.
