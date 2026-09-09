# OpenNIC Shell Setup Guide

Building the default [OpenNIC Shell](https://github.com/Xilinx/open-nic-shell), installing the [OpenNIC driver](https://github.com/Xilinx/open-nic-driver), and validating with a 2-port loopback test on a Xilinx Alveo U250.

## System Requirements

| Component | Details |
|-----------|---------|
| Board | Xilinx Alveo U250 |
| Machine | `uno250` |
| Vivado | 2021.1 (at `/tools/Xilinx/Vivado/2021.1/`) |
| OS | Ubuntu 20.04, kernel 5.15.x |
| Disk | Build output goes in the repo (`~/research/open-nic-shell/build/`), ~15–20 GB. Confirm ≥25 GB free on `/home/`. |
| QSFP cables | Both ports connected back-to-back for loopback testing |

---

## Part 1: Environment Setup

### 1.1 Vivado

Source before any build or programming step. Don't add to `.bashrc` permanently — it alters `PATH`/`LD_LIBRARY_PATH` in ways that can interfere with other toolchains. Add an alias instead:

```bash
alias setup-vivado='source /tools/Xilinx/Vivado/2021.1/settings64.sh'
```

### 1.2 Conda

If installed, disable base-env auto-activation to avoid interference:

```bash
conda config --set auto_activate_base false
```

---

## Part 2: CMAC License

The shell's `cmac_usplus` IP (100G Ethernet) needs a real license — the default `Design_Linking` license is **not sufficient**.

> Skipping this fails at `write_bitstream`: `ERROR: This design contains one or more cells for which bitstream generation is not permitted: cmac_port[0]...i_cmac_usplus_0_top (<encrypted cellview>)`

### 2.1 Get the license

1. [xilinx.com/getlicense](https://www.xilinx.com/getlicense), sign in.
2. Search `100` (100G Networking licenses), select **UltraScale+**.
3. License type **Node Locked** (not Floating — that needs a license daemon).
4. Host ID = machine's MAC address:

```bash
ip link show | grep -v lo | grep "link/ether" | awk '{print $2}' | head -1 | tr -d ':' | tr 'a-z' 'A-Z'
```

5. Download the `.lic` file.

### 2.2 Install

```bash
cp ~/your_license.lic /tools/Xilinx/Vivado/2021.1/data/ip/core_licenses/
```

Vivado auto-picks up all `.lic` files there — no env var or daemon needed.

### 2.3 Verify

```bash
cat > /tmp/check_license.tcl << 'EOF'
create_project -in_memory -part xcu250-figd2104-2l-e
create_ip -name cmac_usplus -vendor xilinx.com -library ip -version 3.1 -module_name cmac_test
generate_target {synthesis} [get_ips cmac_test]
exit
EOF

setup-vivado
vivado -mode batch -source /tmp/check_license.tcl 2>&1 | grep -i "license\|error\|permit"
```

Success: only `WARNING` about `cmac_an_lt` (expected), no `ERROR` or "not permitted".

---

## Part 3: Build OpenNIC Shell

### 3.1 Clone

```bash
cd ~/research
git clone https://github.com/Xilinx/open-nic-shell.git
```

### 3.2 Build

Run from `script/` — it locates the repo root via `[file normalize ..]` relative to cwd.

> **Critical:** always `rm -rf` the build directory before rebuilding with different parameters. `-rebuild 1` only clears the Vivado project, **not** the IP cache (`vivado_ip/`) — a stale cache builds QDMA with the wrong PF count and the bitfile silently produces fewer interfaces than expected.

```bash
setup-vivado
rm -rf ~/research/open-nic-shell/build/au250_loopback_test
cd ~/research/open-nic-shell/script

nohup vivado -mode batch \
  -source build.tcl \
  -tclargs -board au250 -num_cmac_port 2 -num_phys_func 2 -tag loopback_test -impl 1 \
  > ~/research/open-nic-logs/build_au250_MM_DD_N.log 2>&1 &
```

| Flag | Value | Notes |
|------|-------|-------|
| `-board` | `au250` | Alveo U250 |
| `-num_cmac_port` | `2` | Both QSFP ports active |
| `-num_phys_func` | `2` | Two PCIe PFs → two host interfaces |
| `-tag` | any string | Names the build output subdirectory |
| `-impl 1` | required | Without it, no implementation run → no bitfile |

> **`-num_qdma`:** don't use `-num_qdma 2` on the au250 — it has one physical PCIe connection, so two QDMA instances need two hard blocks (au45n-only) and synthesis fails with `module 'qdma_no_sriov_1' not found`. Use `-num_phys_func 2` instead: two PCIe PFs from one QDMA.

Monitor: `tail -f ~/research/open-nic-logs/build_au250_MM_DD_N.log`

Build time ~**4–6 hours**. Done when you see `INFO: [Common 17-206] Exiting Vivado` with no `Failed run` above it.

Bitfile: `~/research/open-nic-shell/build/au250_loopback_test/open_nic_shell/open_nic_shell.runs/impl_1/open_nic_shell.bit`

---

## Part 4: Program the FPGA

### 4.1 Start the hardware server

```bash
/tools/Xilinx/Vivado/2021.1/bin/hw_server &
```

### 4.2 Program via JTAG

```bash
cat > /tmp/program_fpga.tcl << 'EOF'
open_hw_manager
connect_hw_server -url localhost:3121
open_hw_target
current_hw_device [lindex [get_hw_devices] 0]
set_property PROGRAM.FILE {/home/chettige/research/open-nic-shell/build/au250_loopback_test/open_nic_shell/open_nic_shell.runs/impl_1/open_nic_shell.bit} [current_hw_device]
program_hw_devices [current_hw_device]
close_hw_target
disconnect_hw_server
exit
EOF

setup-vivado
vivado -mode batch -source /tmp/program_fpga.tcl
```

Takes ~1–2 min; success ends with `INFO: [Common 17-206] Exiting Vivado`.

### 4.3 Reboot

> **Never** use PCIe rescan instead of rebooting — the post-reprogram PCIe link is unstable and loading the driver against it hangs the system. Always **warm reboot** (`sudo reboot`): keeps the FPGA powered (bitfile retained) while PCIe trains cleanly from the OS.
>
> A hard reset or power cycle erases the JTAG bitfile — the FPGA reverts to its factory image. Reprogram + warm reboot if this happens.

```bash
sudo reboot
```

Verify both PFs after reboot:

```bash
lspci | grep -i xilinx
# Expected:
# 17:00.0 Network controller: Xilinx Corporation Device 903f  <- PF0
# 17:00.1 Network controller: Xilinx Corporation Device 913f  <- PF1
#
# "Serial controller" instead → factory image loaded, reprogram + reboot.
# Only one entry (903f) → build wasn't clean, rebuild with rm -rf first.
```

---

## Part 5: Install the OpenNIC Driver

### 5.1 Clone and build

```bash
cd ~/research
git clone https://github.com/Xilinx/open-nic-driver.git
cd open-nic-driver
make
```

> Must compile against the running kernel — after a kernel update, `make clean && make` again.

### 5.2 Load

```bash
sudo insmod onic.ko
dmesg | tail -30
```

2-port build, expected dmesg:

```
onic 0000:17:00.0: enabling device (0100 -> 0102)
onic 0000:17:00.0: device is a master PF
onic 0000:17:00.0: Number of CMAC instances = 2
onic 0000:17:00.0: Setup IRQ vector 66 with name onic23s0f0-0
...
onic 0000:17:00.1: enabling device (0100 -> 0102)
onic 0000:17:00.1: Number of CMAC instances = 2
onic 0000:17:00.1: Setup IRQ vector 76 with name onic23s0f1-0
...
onic 0000:17:00.0 ens4f0: renamed from onic23s0f0
onic 0000:17:00.1 ens4f1: renamed from onic23s0f1
```

Two interfaces appear — `ens4f0` (PF0, QSFP0), `ens4f1` (PF1, QSFP1). Verify carrier:

```bash
ip link show | grep -E "onic|ens"
cat /sys/class/net/ens4f0/carrier   # expect: 1
cat /sys/class/net/ens4f1/carrier   # expect: 1
```

`carrier: 1` = CMAC sees a physical signal. `0` → check the cable seating.

---

## Part 6: Loopback Test

With QSFP ports cabled back-to-back, packets from `ens4f0` travel:

```
ens4f0 → QDMA PF0 → CMAC0 TX → QSFP0 → cable → QSFP1 → CMAC1 RX → QDMA PF1 → ens4f1
```

### 6.1 Why a network namespace is required

A plain `ping` between two IPs on the same host fails even with working hardware: the kernel sees the destination is local and short-circuits the ICMP reply internally, never touching the FPGA or cable — 100% loss despite a functional path.

Fix: move `ens4f1` into its own network namespace. Namespaces have no shared routing, so traffic to the default namespace must actually traverse the hardware.

### 6.2 Run the test

```bash
sudo ip netns add ns1
sudo ip link set ens4f1 netns ns1
sudo ip netns exec ns1 ip addr add 192.168.100.2/24 dev ens4f1
sudo ip netns exec ns1 ip link set ens4f1 up
sudo ip netns exec ns1 ip link set lo up

sudo ip addr add 192.168.100.1/24 dev ens4f0

ping -c 5 192.168.100.2 -I ens4f0
```

Expected:
```
64 bytes from 192.168.100.2: icmp_seq=1 ttl=64 time=0.281 ms
64 bytes from 192.168.100.2: icmp_seq=2 ttl=64 time=0.208 ms
...
5 packets transmitted, 5 received, 0% packet loss
```

~0.2ms RTT is expected for a hardware loopback through the FPGA.

### 6.3 Clean up

```bash
sudo ip netns del ns1
sudo ip addr flush dev ens4f0
```

---

## Troubleshooting

### `write_bitstream` fails with CMAC license error
Missing/incorrect `cmac_usplus` node-locked license — see [Part 2](#part-2-cmac-license). License type must be **Node Locked**, Host ID must match the machine's MAC.

### Synthesis fails with `module 'qdma_no_sriov_1' not found`
`-num_qdma 2` isn't supported on the au250 (one PCIe connection). Use `-num_phys_func 2`.

### Only one interface after loading the driver (`lspci` shows only `17:00.0`)
Stale IP cache from a `-num_phys_func 1` build; `-rebuild 1` doesn't clear it. `rm -rf` the build directory and rebuild:
```bash
rm -rf ~/research/open-nic-shell/build/au250_loopback_test
```

### `insmod: ERROR: could not insert module onic.ko: Invalid parameters`
Kernel changed since compile. `cd ~/research/open-nic-driver && make clean && make`

### Ping fails with `Destination Host Unreachable`
ARP not resolving — interfaces must be in separate namespaces, see [6.1](#61-why-a-network-namespace-is-required). Without isolation the kernel short-circuits ARP internally.

### Ping sends but no replies (100% loss, no errors)
Same root cause — ICMP replies routed internally by the kernel. Use the namespace approach in [6.2](#62-run-the-test).

### System hangs after loading the driver
FPGA was JTAG-programmed without a warm reboot first — unstable PCIe. Hard reset, reprogram, `sudo reboot`, then load the driver.

### After hard reset, `lspci` shows "Serial controller"
Hard reset erased the JTAG bitfile (FPGA config is volatile SRAM). Reprogram (Part 4) and warm reboot.
