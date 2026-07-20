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
