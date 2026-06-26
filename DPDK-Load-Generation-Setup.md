# DPDK Load-Generation Setup (100 GbE hardware testing)

How to drive the graph plugin at **100 GbE line rate** on hardware by feeding QDMA
with **DPDK + the Xilinx QDMA poll-mode driver (PMD)** — the same method as the
reference design (Han et al., *Anonymized Network Sensing Graph Challenge*, arXiv
2409.07374). This page is self-contained and reproducible; the
[Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide) Part 5 links here.

The scapy-based functional tests (Testing Guide Part 4) top out far below line rate.
DPDK bypasses the kernel and feeds QDMA H2C at tens of Mpps, so we can measure real
throughput and replay arbitrary datasets **with no FPGA rebuild**.

> **Result:** at packet sizes ≥ ~260 B the plugin runs at **~100 Gbps line rate,
> drop-free** (91:1 aggregation, 0 errors). Only all-min-size traffic is host-feed
> limited — a host packet-rate limit, not the plugin.

---

## 1. Topology (one U250, two QSFP ports cabled back-to-back)

Both PFs are DPDK-owned; the loopback cable makes one card sender **and** receiver:

```
pktgen TX  (PF0 = 0000:17:00.0)  --H2C--> QDMA -> CMAC0 -> QSFP0
                                                              | loopback cable
                                                              v
pktgen RX  (PF1 = 0000:17:00.1) <--C2H--  QDMA <- graph plugin <- CMAC1 <- QSFP1
```

`pktgen` transmits on **port 0**; the plugin extracts+aggregates and the `0x88B5`
frames come back on **port 1**.

---

## 2. Prerequisites

- OpenNIC shell built `-num_cmac_port 2 -num_phys_func 2` with the graph plugin,
  programmed and warm-rebooted (Testing Guide Parts 2–3). Card = Alveo U250,
  PCIe **Gen3 x16**, PFs `0000:17:00.0` / `0000:17:00.1` (vendor `10ee`, dev
  `903f`/`913f`).
- Ubuntu 20.04, the two QSFP ports cabled back-to-back (carrier up on both).
- Build deps:
  ```bash
  sudo apt-get install -y build-essential libnuma-dev libpcap-dev \
       pkg-config python3-pyelftools ninja-build
  pip3 install --user meson ninja        # newer meson/ninja than apt; land in ~/.local/bin
  hash -r
  ```

> **IOMMU is off on this host** (`/proc/cmdline` has no `intel_iommu=on`,
> `/sys/kernel/iommu_groups` empty). We use vfio-pci in **no-IOMMU mode** — fine for
> a dedicated test rig. (Enabling IOMMU + a reboot is the alternative.)

---

## 3. Build (one time)

### 3.1 Patched QDMA PMD

The **stock** QDMA PMD does *not* work with OpenNIC (see §7). Use the pinned
`dma_ip_drivers` commit + the `Xilinx/open-nic-dpdk` patch set:

```bash
cd ~
git clone https://github.com/Xilinx/dma_ip_drivers.git
cd dma_ip_drivers && git checkout 7859957 && cd ~
git clone https://github.com/Xilinx/open-nic-dpdk
cp open-nic-dpdk/*.patch dma_ip_drivers/
cd dma_ip_drivers && git apply *.patch && cd ~
ls open-nic-dpdk/*.patch     # expect 0001..0005
```
Patches `0003` (C2H completion) and `0005` (H2C descriptor) are the ones that adapt
the PMD to OpenNIC's framing.

### 3.2 DPDK 20.11 with the patched driver

```bash
cd ~ && wget https://fast.dpdk.org/rel/dpdk-20.11.9.tar.xz && tar xf dpdk-20.11.9.tar.xz
cd ~/dpdk-stable-20.11.9
cp -r ~/dma_ip_drivers/QDMA/DPDK/drivers/net/qdma drivers/net/
cp -r ~/dma_ip_drivers/QDMA/DPDK/examples/qdma_testapp examples/
# add 'qdma' to the drivers list in drivers/net/meson.build
$EDITOR drivers/net/meson.build       # add  'qdma',  to  drivers = [ ... ]
grep -n "'qdma'" drivers/net/meson.build
meson build && ninja -C build
ls build/drivers/librte_net_qdma.so   # PMD built
```

> **Gotcha — DPDK version macro.** If the qdma build fails with
> `fatal error: ethdev_driver.h: No such file or directory`, the PMD is compiling
> for the wrong DPDK version. Edit `drivers/net/qdma/meson.build` and set
> `-DQDMA_DPDK_20_11` (not `22_11`) to match DPDK 20.11, then rebuild. (At commit
> `7859957` this is usually already correct.)

**Install** so `pkg-config` can find DPDK (pktgen needs this). `meson`/`ninja` from
`pip --user` live in `~/.local/bin`, which `sudo` drops from `PATH` *and* whose
Python modules root can't import — preserve both:

```bash
sudo env "PATH=$PATH" "PYTHONPATH=$HOME/.local/lib/python3.8/site-packages" \
     ninja -C ~/dpdk-stable-20.11.9/build install
sudo ldconfig
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig:$PKG_CONFIG_PATH
pkg-config --modversion libdpdk        # must print 20.11.x
```

### 3.3 pktgen (the load generator)

```bash
cd ~ && wget https://git.dpdk.org/apps/pktgen-dpdk/snapshot/pktgen-dpdk-pktgen-20.11.3.tar.xz
tar xf pktgen-dpdk-pktgen-20.11.3.tar.xz && cd pktgen-dpdk-pktgen-20.11.3
make RTE_SDK=~/dpdk-stable-20.11.9 RTE_TARGET=build
ls Builddir/app/pktgen                 # binary (note: NOT usr/local/bin)
```

### 3.4 pcimem (register poker for the OpenNIC steering init)

```bash
cd ~ && git clone https://github.com/billfarrow/pcimem && cd pcimem && make
```

---

## 4. Per-run setup (the steering re-init — **every launch**)

OpenNIC's QDMA-subsystem steering + CMAC-enable registers live in the QDMA reset
domain, so **vfio-pci wipes them every time a DPDK app exits.** Symptom: the first
run after init works, the next shows no Port-1 RX. So re-run the init before **every**
pktgen/testpmd launch.

Use the repo helper [`test/onic_dpdk_reinit.sh`](https://github.com/tchanah/open-nic-graph-plugin/blob/master/test/onic_dpdk_reinit.sh):

```bash
~/research/open-nic-graph-plugin/test/onic_dpdk_reinit.sh
```

It performs the sequence below (unbinding is required — the sysfs `resource2` mmap
only decodes when no driver holds the device, and reads `0xFFFFFFFF` otherwise):

```bash
DEVBIND=~/dpdk-stable-20.11.9/usertools/dpdk-devbind.py
PCIMEM=~/pcimem/pcimem
RES=/sys/bus/pci/devices/0000:17:00.0/resource2

sudo modprobe vfio-pci
echo 1 | sudo tee /sys/module/vfio/parameters/enable_unsafe_noiommu_mode
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

sudo $DEVBIND -u 0000:17:00.0 0000:17:00.1          # detach for register access
sudo setpci -s 17:00.0 COMMAND=0x02                 # enable memory space
sudo setpci -s 17:00.1 COMMAND=0x02
sudo $PCIMEM $RES 0x1000 w 0x1          # QCONF func0: qbase=0, numq=1
sudo $PCIMEM $RES 0x2000 w 0x00010001   # QCONF func1: qbase=1, numq=1  (H2C steering)
sudo $PCIMEM $RES 0x8014 w 0x1          # CMAC0 enable
sudo $PCIMEM $RES 0x800c w 0x1
sudo $PCIMEM $RES 0xC014 w 0x1          # CMAC1 enable
sudo $PCIMEM $RES 0xC00c w 0x1
sudo $DEVBIND -b vfio-pci 0000:17:00.0 0000:17:00.1
```
Each `pcimem` write must read back the value (not `0xFFFFFFFF`). Register offsets/
values mirror `open-nic-driver/onic_register.h` (`QDMA_FUNC_OFFSET_QCONF`, CMAC region).

---

## 5. Run the tests

### 5.1 Bandwidth sweep (built-in generator, no pcap)

```bash
~/research/open-nic-graph-plugin/test/onic_dpdk_reinit.sh      # always first
cd ~/pktgen-dpdk-pktgen-20.11.3
sudo ./Builddir/app/pktgen -l 4-10 -n 4 \
  -a 0000:17:00.0 -a 0000:17:00.1 -d librte_net_qdma.so \
  -- -m [6:7].0 -m [8:9].1
```
At the `Pktgen:/>` prompt, for each size:
```
set 0 size 512        # then 1024, 1500, 128, ...
start 0
                      # read MBits/s Tx LIVE (the post-stop snapshot reads 0)
stop 0
```
Throughput = `Pkts/s Max/Tx` × size × 8. Sanity: `Tx Pkts ÷ Rx Pkts` should be
**91.0** (aggregation), `Errors 0/0`.

### 5.2 Replay a real trace

Raw-IP captures (`DLT_RAW`) have no Ethernet header — encapsulate a slice first with
[`test/pcap_prep.py`](https://github.com/tchanah/open-nic-graph-plugin/blob/master/test/pcap_prep.py)
(streams huge files, stops after N):
```bash
cd ~/research/open-nic-graph-plugin/test
./pcap_prep.py -i /scratch/data/<trace>.pcap -o /scratch/data/graph_slice.pcap -n 5000
```
Assign the slice to port 0 (pktgen loops it — a small slice is enough):
```bash
~/research/open-nic-graph-plugin/test/onic_dpdk_reinit.sh
cd ~/pktgen-dpdk-pktgen-20.11.3
sudo ./Builddir/app/pktgen -l 4-10 -n 4 \
  -a 0000:17:00.0 -a 0000:17:00.1 -d librte_net_qdma.so \
  -- -m [6:7].0 -m [8:9].1 -s 0:/scratch/data/graph_slice.pcap
```
```
enable 1 capture      # capture returned 0x88B5 frames on the RX port
enable 0 pcap         # replay the slice (not the default packet)
start 0
... ~1-2 s ...
stop 0
disable 1 capture     # writes port-1-<ts>.pcap (note the printed filename)
quit
```
Decode the captured frames with the existing tooling:
```bash
cd ~/research/open-nic-graph-plugin/test
./graph_dump.py -f /path/to/port-1-*.pcap -v | head    # version=2, drop_count=0, records
```

---

## 6. Measured results (2026-06-26, single U250, single H2C queue)

| Packet size | Max Tx (Mpps) | Throughput (L2) | Limited by |
|-------------|---------------|-----------------|------------|
| 64 B (pcap replay) | 33.0 | ~17 Gbps | host packet-rate |
| 128 B | 44.8 | ~46 Gbps | host packet-rate (~44.8 Mpps gen ceiling) |
| 512 B | 23.9 | **~98 Gbps** | **line rate** |
| 1024 B | 12.2 | **~99.6 Gbps** | **line rate** |
| 1500 B | 8.38 | **~100 Gbps** | **line rate** |

Every size: aggregation **exactly 91:1**, `Errors 0/0`, `drop_count=0`.
**Crossover ≈ 260 B** — packets ≥ ~260 B saturate the 100 G CMAC; smaller ones are
host feed-rate (descriptor-rate) limited at ~44.8 Mpps. At the paper's **512 B we hit
~98 Gbps** (vs their ~94). The 60 GB anonymized-scan trace (all 40 B min-size) sits at
the worst end (~17 Gbps) — that shortfall is the host feed rate, not the plugin (sim
clears the datapath to line rate; see Testing Guide Part 1).

True **min-size at line rate** would need an in-FPGA AXI-Stream generator (no host feed
involved) — the one remaining hardware follow-on.

---

## 7. Why this is needed (root cause)

OpenNIC wraps the QDMA IP with its own subsystem that **steers H2C by QID**
(`qdma_subsystem_function.sv`: `h2c_q_in_range = qid ∈ [q_base, q_base+num_q)`). The
`onic` kernel driver programs those steering registers (QCONF) + the indirection table
+ CMAC enables at probe. The **stock** QDMA DPDK PMD does none of that, so its H2C
packets enter QDMA (TX counter climbs) but are **dropped before the CMAC** — TX flies,
nothing returns. The fix is two-fold and both parts are required:

1. The `Xilinx/open-nic-dpdk` **patches** adapt the H2C descriptor (`0005`) and C2H
   completion (`0003`) structures to OpenNIC.
2. The **`pcimem` register init** replicates what `onic` does (QCONF for func0/func1 =
   `qbase=funcid, numq=1`, plus CMAC0/CMAC1 enable). Because these sit in the QDMA
   reset domain, vfio wipes them on every app exit → re-init each run (§4).

---

## 8. Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `fatal error: ethdev_driver.h: No such file` building qdma | DPDK version macro wrong — set `-DQDMA_DPDK_20_11` in `drivers/net/qdma/meson.build`. |
| pktgen build: `Dependency "libdpdk" not found` | DPDK not installed / not on `PKG_CONFIG_PATH`. `ninja … install` (preserve `PATH`+`PYTHONPATH` under sudo), `ldconfig`, set `PKG_CONFIG_PATH`. |
| `sudo: ninja: command not found` / `No module named 'mesonbuild'` | `meson`/`ninja` in `~/.local`; run install via `sudo env "PATH=$PATH" "PYTHONPATH=$HOME/.local/lib/python3.8/site-packages" ninja … install`. |
| `pcimem` readback `0xFFFFFFFF` | BAR2 memory decode off — unbind PF from vfio, `setpci -s <bdf> COMMAND=0x02`, then poke (the reinit script does this). |
| TX climbs but Port-1 RX = 0 | Steering not programmed (or stock unpatched PMD). Apply patches + run the `pcimem` init. |
| First run works, next run no RX | vfio reset on app exit wiped the steering — re-run `onic_dpdk_reinit.sh` before every launch. |
| `MBits/s Rx/Tx: 0/0` in stats | That's the *instantaneous* rate, snapshotted after `stop`. Read it while traffic is running, or compute from `Pkts/s Max/Tx`. |
| testpmd warns "Failed to set MTU" / promiscuous unsupported | Harmless — the OpenNIC QDMA PMD doesn't implement those control ops; the port still works. |

---

## See also

- [Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide) — sim, build, bring-up, functional + Part 5 throughput.
- Repo: `test/DPDK_LOADGEN.md` (terse version), `test/onic_dpdk_reinit.sh`, `test/pcap_prep.py`.
- Reference: Han et al., arXiv 2409.07374; `Xilinx/open-nic-dpdk`; `Xilinx/dma_ip_drivers`.
