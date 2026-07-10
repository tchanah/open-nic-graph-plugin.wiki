# DPDK Load-Generation Setup (100 GbE)

Drive the graph plugin at line rate with **DPDK + the Xilinx QDMA PMD (patched for
OpenNIC)** and replay arbitrary pcaps with **no FPGA rebuild**. Linked from
[Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide) Part 5.

**Record format: v3** (`version 0x03`, 32 B records → **45:1** aggregation). Results on a
single U250: ≥512 B at **~100 Gbps line rate, drop-free**; **multi-queue min-size ≥100 Mpps
drop-free** (host/PCIe-limited, plugin ~163 Mpps in sim); and the **full 57 GB real scan
trace — all 1,073,741,824 packets — streamed drop-free** via `graph_replay` (`drop_count=0`,
tag OK, contiguous) in **one pass at 15.20 Mpps / 70.7 s** (lz4-in-RAM, multi-queue). The
bandwidth-sweep table further down is **v2 (91:1) historical data**.

## Measured rates — summary

Every min-size rate we recorded, synthetic and real-trace, across sim and hardware. The
hardware max is **~100 Mpps** — the **host/PCIe x16 ceiling** (H2C + C2H share the link), *not*
the plugin (~163 Mpps in sim, above line rate). 100GbE min-size line rate = 148.8 Mpps.

| Test | Data | Setup | Result | Bound by |
|------|------|-------|--------|----------|
| cocotb `run_test_sustained` | synth min-size + IFG | sim, ideal sink | **0 drops** at real 100GbE min-size | — (datapath sustains) |
| cocotb datapath ceiling | synth | sim, 512 b × 250 MHz | **~163 Mpps** internal | plugin packetizer (theoretical) |
| DPDK single queue | synth (pktgen gen) | `NUMQ=1` | **~16.5 Mpps** | one TX core |
| DPDK multi-queue ramp | synth (pktgen gen) | `NUMQ=1/2/4/8` | **16.5 / 76 / 100 / 99 Mpps** | host/PCIe x16 by NQ=4 |
| DPDK multi-queue, real trace | real scan trace, 8 small hugepage-fit slices (~200 k pkts/queue) | `NUMQ=8` | **~99 Mpps**, Tx:Rx=45, drop=0 | host/PCIe x16 |
| `graph_replay` full trace, raw | real 57 GB (HDD) | `NQ=1` | **3.48 Mpps / 308.3 s**, all 1.07 B pkts, drop=0 | HDD ~191 MB/s (disk saturated) |
| `graph_replay` full trace, ramp | real 57 GB (lz4-in-RAM) | `NQ=2/4` | **13.12 / 15.20 Mpps** (per-worker TX pools) | NQ=2 worker-bound; NQ=4 reader-bound |
| `graph_replay` full trace, final | real 57 GB (lz4-in-RAM) | `NQ=4` | **15.20 Mpps / 70.7 s**, all 1.07 B pkts, drop=0 | single reader core (~18 turbo → ~13.4 after PL1 throttle) |

The two **~100 Mpps** rows (built-in generator and real per-queue pcap) are the headline
line-rate result. `graph_replay` is a different job — the whole unique trace through the plugin
in *one streamed pass*, so it's paced by the single reader core (~15 Mpps), not chasing peak Mpps.

## Topology

Both PFs DPDK-owned; QSFP ports cabled back-to-back. `pktgen` TX on **port 0**, the
plugin's `0x88B5` frames return on **port 1**:

```
pktgen TX (PF0 17:00.0) → QDMA H2C → CMAC0 → QSFP0 ==loop== QSFP1 → CMAC1 → plugin → QDMA C2H → PF1 17:00.1 RX
```

## Prerequisites

- OpenNIC shell `-num_cmac_port 2 -num_phys_func 2` + graph plugin, programmed,
  warm-rebooted. PFs `0000:17:00.0` / `0000:17:00.1`. PCIe Gen3 x16.
- Ubuntu 20.04, QSFP ports cabled back-to-back (carrier up on both).
- `sudo apt install -y build-essential libnuma-dev libpcap-dev pkg-config python3-pyelftools ninja-build`
- `pip3 install --user meson ninja && hash -r`

> **Caveat — IOMMU off** on this host. We use vfio-pci **no-IOMMU** mode (set in the
> reinit script). Fine for a dedicated rig.

## Build (one time)

```bash
# 1. patched QDMA PMD = dma_ip_drivers@7859957 + open-nic-dpdk patches
cd ~ && git clone https://github.com/Xilinx/dma_ip_drivers.git
cd dma_ip_drivers && git checkout 7859957 && cd ~
git clone https://github.com/Xilinx/open-nic-dpdk
cp open-nic-dpdk/*.patch dma_ip_drivers/ && (cd dma_ip_drivers && git apply *.patch)

# 2. DPDK 20.11 with the patched qdma driver
cd ~ && wget https://fast.dpdk.org/rel/dpdk-20.11.9.tar.xz && tar xf dpdk-20.11.9.tar.xz
cd ~/dpdk-stable-20.11.9
cp -r ~/dma_ip_drivers/QDMA/DPDK/drivers/net/qdma drivers/net/
cp -r ~/dma_ip_drivers/QDMA/DPDK/examples/qdma_testapp examples/
$EDITOR drivers/net/meson.build        # add  'qdma',  to the drivers = [ ... ] list
meson build && ninja -C build
ls build/drivers/librte_net_qdma.so    # built

# 3. install so pkg-config finds DPDK (meson/ninja are in ~/.local → preserve PATH+PYTHONPATH under sudo)
sudo env "PATH=$PATH" "PYTHONPATH=$HOME/.local/lib/python3.8/site-packages" \
     ninja -C ~/dpdk-stable-20.11.9/build install && sudo ldconfig
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig:$PKG_CONFIG_PATH
pkg-config --modversion libdpdk        # must print 20.11.x

# 4. pktgen + pcimem
cd ~ && wget https://git.dpdk.org/apps/pktgen-dpdk/snapshot/pktgen-dpdk-pktgen-20.11.3.tar.xz
tar xf pktgen-dpdk-pktgen-20.11.3.tar.xz
cd pktgen-dpdk-pktgen-20.11.3 && make RTE_SDK=~/dpdk-stable-20.11.9 RTE_TARGET=build
cd ~ && git clone https://github.com/billfarrow/pcimem && (cd pcimem && make)
```

> **Build caveats**
> - qdma build error `ethdev_driver.h: No such file` → wrong DPDK version macro; set
>   `-DQDMA_DPDK_20_11` in `drivers/net/qdma/meson.build`.
> - pktgen `Dependency "libdpdk" not found` → step 3 (install + `PKG_CONFIG_PATH`) not done.
> - pktgen binary is at `Builddir/app/pktgen` (not `usr/local/bin`).

## Per-run register init (before EVERY launch)

OpenNIC's steering/CMAC registers sit in the QDMA reset domain → **vfio wipes them
when a DPDK app exits**. Symptom: first run works, next shows no port-1 RX. Run the
helper before each launch:

```bash
~/research/open-nic-graph-plugin/test/onic_dpdk_reinit.sh
```

It restores the whole DPDK env a reboot clears (loads vfio-pci, no-IOMMU mode, hugepages),
unbinds the PFs, pokes the registers via `pcimem` (QCONF func0/func1 + CMAC0/CMAC1 enable —
values mirror `open-nic-driver/onic_register.h`), and rebinds to vfio-pci. Unbinding is
required — `pcimem` reads `0xFFFFFFFF` while vfio holds the device. **Knobs:** `NUMQ=N` (H2C
queues for the multi-queue ramp, default 1), `HUGEPAGES=K` (2 MB pages, default 4096).

## Run

### Bandwidth sweep (built-in generator)
```bash
~/research/open-nic-graph-plugin/test/onic_dpdk_reinit.sh
cd ~/pktgen-dpdk-pktgen-20.11.3
sudo ./Builddir/app/pktgen -l 4-10 -n 4 \
  -a 0000:17:00.0 -a 0000:17:00.1 -d librte_net_qdma.so -- -m [6:7].0 -m [8:9].1
```
At `Pktgen:/>`: `set 0 size 512` → `start 0` → read `MBits/s Tx` **live** → `stop 0`.
Throughput = `Pkts/s Max/Tx` × size × 8. Check `Tx ÷ Rx = 45.0` (v3; was 91.0 in v2), `Errors 0/0`.

### Replay a real pcap
Raw-IP (`DLT_RAW`) traces need Ethernet encapsulation first:
```bash
cd ~/research/open-nic-graph-plugin/test
./pcap_prep.py -i /scratch/data/<trace>.pcap -o /scratch/data/graph_slice.pcap -n 5000
```
**Fixed-size sweep (per arXiv:2409.07374):** CAIDA traces are header-only (anonymized,
no payload) — pad each packet with zeros to the target frame size, recomputing IP
len/checksum. Writes one pcap per size next to the input
(`graph_slice_64.pcap` … `graph_slice_1518.pcap`):
```bash
./pcap_pad_sizes.py -i /scratch/data/graph_slice.pcap   # default sizes: 64,128,256,512,1024,1518
```
> Use a **small slice** (5 000–10 000 packets) to keep pktgen startup fast and mbuf
> pool usage low. Very large slices (≥500k packets) exhaust pktgen's hugepage mbuf pool
> at init and **panic** (`!PANIC!: Cannot init port 0 for N PCAP packets`) — that is the
> hard ceiling. Always generate the slice from the **original raw-IP source** with
> `pcap_prep.py`; re-running it on an already-encapsulated pcap silently corrupts every
> frame (double-encapsulation, `ip.version≠4`) producing zero plugin output.

Launch with `-s 0:/scratch/data/graph_slice_<size>.pcap` added (pktgen loops the slice). Then:
```
enable 1 capture
enable 0 pcap
start 0
... ~2 s ...
stop 0
disable 1 capture        # writes port-1-<ts>.pcap
quit
```
Decode: `./graph_dump.py -f port-1-*.pcap -v | head` → `version=3`, `drop_count=0`, `tag=OK`, records.

## Results (2026-06-26 synthetic / 2026-06-29 CAIDA pcap)

Sizes match arXiv:2409.07374 Table I. **Synthetic** = pktgen built-in generator (`set 0 size N`).
**CAIDA pcap** = CAIDA Equinix-Chicago 2022-01-02 anonymized trace, 5 000-packet slice,
zero-padded to fixed sizes per the paper methodology. All CAIDA runs: `drop_count=0`,
`version=0x02`, agg ratio exactly **91:1**, `Errors 0/0`. Port-1 captures (one per size):
`test/results/graph_slice_out_<size>.pcap` — decode with `./graph_dump.py -f <file> -v | head`.

Paper = arXiv:2409.07374 Han et al., U280 FPGA, CAIDA Equinix-Chicago 2016, same zero-pad methodology.

| Size   | Synth pps   | Synth Gbps | CAIDA pps   | CAIDA Gbps | Agg ratio | Paper pps  | Paper Gbps |
|--------|------------|-----------|------------|-----------|-----------|-----------|-----------|
| 64 B   | 33,000,000 | 17.0      | 33,202,720 | 17.0      | 91:1      | 41,210,656 | 27.7      |
| 128 B  | 44,800,000 | 45.9      | 33,339,712 | 34.1      | 91:1      | 39,790,209 | 47.4      |
| 256 B  | 37,461,184 | 76.7      | 28,583,648 | 58.6      | 91:1      | 35,098,591 | 77.7      |
| 512 B  | 23,900,000 | **98.0**  | 19,855,136 | 81.4      | 91:1      | 22,428,831 | 94.2      |
| 1024 B | 12,200,000 | **99.9**  | 12,160,768 | **99.7**  | 91:1      | 11,447,680 | 95.8      |
| 1518 B | 8,234,624  | **100.0** | 8,228,096  | **99.8**  | 91:1      | 7,746,182  | 95.4      |

**Synthetic crossover ≈ 260 B**: ≥260 B saturates the 100 G CMAC; smaller is host feed-rate
limited (~44.8 Mpps single queue peak). **CAIDA pcap crossover ≈ 1024 B**: pcap replay reads
each packet from the preloaded mbuf pool, adding per-packet memory-bandwidth overhead that
shifts the line-rate crossover right. At ≥1024 B both modes converge to line rate (< 1 Gbps
apart). The 512 B CAIDA result (81.4 Gbps) is confirmed across two independent runs (< 0.1%
variance) — not measurement noise.

To raise small-packet rate, scale **multiple H2C queues** (`numq>1` + matching pktgen queues)
— keep traffic on the real ingress path.

## Multi-queue (per-queue pcap) — real trace toward line rate

A single H2C queue tops out at ~16.5 Mpps min-size (one TX core). Scale with **`NUMQ=N`** on
the reinit — it programs `QCONF func0 = (qbase 0, numq N)` and `func1 = (qbase N, numq 1)`
(`NUMQ=1` reproduces the original values exactly). The **built-in generator** plateaus at
~100 Mpps by 4 queues — the host/PCIe x16 ceiling (H2C + C2H share the link); the plugin
(~163 Mpps in sim) is never the limit.

For the **real trace**, pktgen replays a **per-queue pcap list** natively — `-s 0:f0,f1,…,f{N-1}`
loads one slice per TX queue. Split the raw trace round-robin into N slices, then launch:
```bash
cd ~/research/open-nic-graph-plugin/test
./pcap_prep.py -i /scratch/data/<trace>.pcap --split 8 --prefix /scratch/data/mq_ -n 1600000
HUGEPAGES=12288 NUMQ=8 ./onic_dpdk_reinit.sh
cd ~/pktgen-dpdk-pktgen-20.11.3
sudo ./Builddir/app/pktgen -l 4-20 -n 4 -a 0000:17:00.0 -a 0000:17:00.1 -d librte_net_qdma.so \
  -- -m [6:7-14].0 -m [16:17].1 \
  -s 0:/scratch/data/mq_0.pcap,/scratch/data/mq_1.pcap,/scratch/data/mq_2.pcap,/scratch/data/mq_3.pcap,/scratch/data/mq_4.pcap,/scratch/data/mq_5.pcap,/scratch/data/mq_6.pcap,/scratch/data/mq_7.pcap
```
`enable 1 capture; enable 0 pcap; set 0 rate 100; start 0` → **8 queues ≈ 99 Mpps real trace,
Tx:Rx = 45, drop_count=0**. Live `Tx:Rx == 45` is a drop detector (> 45 ⇒ drops, no capture
needed). **Sizing:** each per-queue pool = `pow2(pkts/queue) × 9.5 KB` (jumbo mbuf), so keep
slices small (≈200k/queue) and set `HUGEPAGES` to fit `NUMQ × pool` (+~20%; keep total ≤ ~32 GB).

## Full 57 GB streaming replay (`graph_replay`)

pktgen can't stream a pcap larger than hugepage RAM (it loads the whole file into mbufs), so
the whole trace needs a **streaming** driver. **`graph_replay.c`** does the whole file in one
process: read raw `DLT_RAW` pcap → **pad to 60 B** (CMAC drops runts) → Ethernet-encapsulate →
TX PF0; drain PF1 and check **every** C2H descriptor live (`drop_count`/`frame_seq`/`version`/
`REC_FIXED` tag) — so no output pcap is needed for verification. Input is a **path or `-`
(stdin)**, so a decompressor can feed it.

### Getting past the disk: lz4-in-RAM + multi-queue
The trace lives on a spinning HDD. Reading it raw (`NQ=1`, straight off `/scratch`) still passes
drop-free but takes **308.3 s at 3.48 Mpps** — right at the disk's own ceiling (~191 MB/s ÷ ~57 B
per pcap record ≈ 3.4 Mpps), i.e. **the platter, not the plugin, sets the pace**. Two levers lift that:
- **Read less from disk.** Keep a **lz4** copy (measured **1.30 GiB/s ≈ 25 Mpps** single-stream
  decode ceiling here, vs zstd's ~30 Mpps-capping single stream) and serve it **from RAM**
  (`/dev/shm`) — at speed the decoder pulls > 1 GB/s, far over the HDD, so the file must be
  RAM-resident. (Decode is *not* the wall — the single reader core caps first, ~18 Mpps.)
- **Parallelize the encap.** `graph_replay` runs **`NQ` TX-worker lcores** fed by one reader lcore
  (parses the pipe, round-robins packet refs); a single RX lcore drains the 45× fewer C2H frames.

```bash
cd ~/research/open-nic-graph-plugin/test
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig:$PKG_CONFIG_PATH
make -f Makefile.graph_replay
# one-time: compress (kept on /scratch); then stage in RAM once per boot
lz4 -1 /scratch/data/20220102-120000.pcap /scratch/data/trace.lz4
cp /scratch/data/trace.lz4 /dev/shm/
# run: NQ=4 TX workers, -l 4-9 = main/RX + reader + 4 workers
NUMQ=4 HUGEPAGES=4096 ./onic_dpdk_reinit.sh
lz4 -dc /dev/shm/trace.lz4 | sudo NQ=4 ./graph_replay -l 4-9 -n 4 \
     -a 0000:17:00.0 -a 0000:17:00.1 -d librte_net_qdma.so -- -
```
Full-trace result (`NQ=4`): **1,073,741,824 packets = 1,073,741,824 records** (23,862,363
frames), `drop_count=0`, tag mismatches 0, version!=3 count 0, `frame_seq` gaps 0, `Tx:Rx =
44.997`, **`RESULT: PASS`** — **15.20 Mpps / 70.7 s**.

Both paths verify identically (`RESULT: PASS`, `drop_count=0`, same 23,862,363 frames); only the
wall-clock differs:

| Source | Setup | Elapsed | Rate | Speed-up |
|--------|-------|---------|------|----------|
| raw pcap off HDD | `NQ=1` | **308.3 s** | 3.48 Mpps | 1× (disk-bound) |
| lz4 in `/dev/shm` | `NQ=4` | **70.7 s** | 15.20 Mpps | **4.4×** |

**Tuning notes** (from the `NQ` ramp + a `STUB=1` reader-isolation run). The run is **two-phase**:
~18 Mpps for the first ~34 s, then a step down to ~13.4 Mpps — that cliff is the CPU's **turbo
power-limit tau** (package drops from the short-term PL2 budget to sustained PL1), *not* the app.
`NQ=4` is the sweet spot (**15.20 Mpps** avg): `NQ=2` is **worker-bound** (13.12 — a maxed
encap/TX worker does only ~7.8 Mpps, so 2 can't feed the reader), and below ~3 workers you starve
the reader. The wall is the **single reader/parse core**: `STUB=1` (workers drop refs, no
encap/TX) tops ~20 Mpps, and lz4 decode alone does ~25 Mpps — both above 18, so neither the codec
nor the TX side is the limit. **Per-worker TX mempools** (each worker its own pool, vs one shared
pool) lifted this from 13.25 → 15.20 by removing cross-core mempool contention; **`NBLK`=32** read
buffers keep the reader from stalling on block recycle. Going past ~18 Mpps needs **multiple reader
cores** (shard the trace into N independently-lz4'd files, one reader each) — the only lever left,
since one reader can't be parallelized on a single sequential stream. That higher rate is **already
proven at ~100 Mpps with pktgen**, so the streamed single-pass number is a coverage demo, not a
peak-Mpps chase. Worker hot-path opts already applied: **bulk mbuf alloc** + **pad-tail-only
memset**. An optional 2nd path arg still records the `0x88B5` frames to
a pcap (slows the run via disk write); re-validate such a recording without OOM:
```bash
./graph_agg_check.py -f /scratch/data/graph_agg_out.pcap    # stdlib-struct streaming; no scapy
```

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| First run works, next no port-1 RX | Re-run `onic_dpdk_reinit.sh` before every launch. |
| TX climbs but port-1 RX = 0 | Steering not programmed / stock unpatched PMD → patches + `pcimem` init. |
| `pcimem` reads `0xFFFFFFFF` | Unbind PF from vfio, `setpci -s <bdf> COMMAND=0x02`, then poke (reinit does this). |
| `MBits/s 0/0` | Instantaneous rate snapshotted after `stop` — read it while running. |
| testpmd "Failed to set MTU"/promisc | Harmless — PMD doesn't implement those ops. |
| pktgen `!PANIC!: Cannot init port 0 for N PCAP packets` | Hugepage shortage — each per-queue pool = `pow2(pkts)×9.5 KB` jumbo mbuf. Shrink the slice (`-n`) or raise `HUGEPAGES=` on the reinit. |
| `graph_replay`: TX runs but `frames received = 0` | Runt frames — CMAC drops < 60 B; the app pads to 60 B (fixed). |
| `graph_replay` stuck ~3.5 Mpps despite `NQ` | Source not RAM-resident (reading `.lz4`/pcap off the HDD) — that *is* the disk ceiling. Stage the `.lz4` in `/dev/shm` and pipe `lz4 -dc`. Also use `NQ=4` (not 8: negative scaling). |
| `graph_replay`: `NQ=N needs M lcores` on start | `-l` core list too small — need `NQ + 2` cores (main/RX + reader + NQ workers), e.g. `NQ=4` → `-l 4-9`. |
| `graph_replay` looks stuck under `\| tee` | stdout was block-buffered — the app sets line-buffering so progress shows live. |
| After Ctrl-C/panic: next app hangs, or `rm /dev/hugepages/*` says "Argument list too long" | Leaked hugepage files → `sudo find /dev/hugepages -mindepth 1 -delete; sudo rm -rf /var/run/dpdk/rte`. |

## Why the patches are needed

OpenNIC steers H2C by QID and `onic` programs the steering registers at probe; the
**stock** PMD doesn't, so its packets are dropped before the CMAC. The
`open-nic-dpdk` patches (H2C descriptor `0005`, C2H completion `0003`) + the `pcimem`
register init replace what `onic` does.
