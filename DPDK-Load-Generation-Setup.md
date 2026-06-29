# DPDK Load-Generation Setup (100 GbE)

Drive the graph plugin at line rate with **DPDK + the Xilinx QDMA PMD (patched for
OpenNIC)** and replay arbitrary pcaps with **no FPGA rebuild**. Linked from
[Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide) Part 5.

**Result (single U250, single H2C queue):** ≥512 B packets run at **~100 Gbps line
rate, drop-free** (91:1 aggregation, 0 errors). Small packets are host-feed limited.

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
- `sudo apt-get install -y build-essential libnuma-dev libpcap-dev pkg-config python3-pyelftools ninja-build`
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

It enables hugepages + vfio no-IOMMU, unbinds the PFs, pokes the registers via
`pcimem` (QCONF func0/func1 + CMAC0/CMAC1 enable — values mirror
`open-nic-driver/onic_register.h`), and rebinds to vfio-pci. Unbinding is required —
`pcimem` reads `0xFFFFFFFF` while vfio holds the device.

## Run

### Bandwidth sweep (built-in generator)
```bash
~/research/open-nic-graph-plugin/test/onic_dpdk_reinit.sh
cd ~/pktgen-dpdk-pktgen-20.11.3
sudo ./Builddir/app/pktgen -l 4-10 -n 4 \
  -a 0000:17:00.0 -a 0000:17:00.1 -d librte_net_qdma.so -- -m [6:7].0 -m [8:9].1
```
At `Pktgen:/>`: `set 0 size 512` → `start 0` → read `MBits/s Tx` **live** → `stop 0`.
Throughput = `Pkts/s Max/Tx` × size × 8. Check `Tx ÷ Rx = 91.0`, `Errors 0/0`.

### Replay a real pcap
Raw-IP (`DLT_RAW`) traces need Ethernet encapsulation first:
```bash
cd ~/research/open-nic-graph-plugin/test
./pcap_prep.py -i /scratch/data/<trace>.pcap -o /scratch/data/graph_slice.pcap -n 5000
```
Launch with `-s 0:/scratch/data/graph_slice.pcap` added (pktgen loops the slice). Then:
```
enable 1 capture
enable 0 pcap
start 0
... ~2 s ...
stop 0
disable 1 capture        # writes port-1-<ts>.pcap
quit
```
Decode: `./graph_dump.py -f port-1-*.pcap -v | head` → `version=2`, `drop_count=0`, records.

## Results (2026-06-26)

| Size | Max Tx (Mpps) | Throughput | Limited by |
|------|---------------|-----------|------------|
| 64 B | 33.0 | ~17 Gbps | host packet-rate |
| 128 B | 44.8 | ~46 Gbps | host packet-rate |
| 512 B | 23.9 | **~98 Gbps** | line rate |
| 1024 B | 12.2 | **~99.6 Gbps** | line rate |
| 1500 B | 8.38 | **~100 Gbps** | line rate |

Crossover ≈ 260 B: ≥260 B saturates the 100 G CMAC; smaller is host feed-rate limited
(~44.8 Mpps single queue). To raise the min-size rate, scale **multiple H2C queues**
(OpenNIC `numq>1` + matching pktgen queues) — keep traffic on the real ingress path.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| First run works, next no port-1 RX | Re-run `onic_dpdk_reinit.sh` before every launch. |
| TX climbs but port-1 RX = 0 | Steering not programmed / stock unpatched PMD → patches + `pcimem` init. |
| `pcimem` reads `0xFFFFFFFF` | Unbind PF from vfio, `setpci -s <bdf> COMMAND=0x02`, then poke (reinit does this). |
| `MBits/s 0/0` | Instantaneous rate snapshotted after `stop` — read it while running. |
| testpmd "Failed to set MTU"/promisc | Harmless — PMD doesn't implement those ops. |

## Why the patches are needed

OpenNIC steers H2C by QID and `onic` programs the steering registers at probe; the
**stock** PMD doesn't, so its packets are dropped before the CMAC. The
`open-nic-dpdk` patches (H2C descriptor `0005`, C2H completion `0003`) + the `pcimem`
register init replace what `onic` does.
