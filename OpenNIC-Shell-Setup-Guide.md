# OpenNIC Shell Setup Guide

This page documents the full process of building the default [OpenNIC Shell](https://github.com/Xilinx/open-nic-shell), installing the [OpenNIC driver](https://github.com/Xilinx/open-nic-driver), and validating the setup with a 2-port loopback test on a Xilinx Alveo U250.

## System Requirements

| Component | Details |
|-----------|---------|
| Board | Xilinx Alveo U250 |
| Machine | `uno250` |
| Vivado | 2021.1 (at `/tools/Xilinx/Vivado/2021.1/`) |
| OS | Ubuntu 20.04, kernel 5.15.x |
| Disk | Build output goes inside the repo (`~/research/open-nic-shell/build/`). A full build consumes 15–20 GB. Confirm at least 25 GB free on `/home/` before building. |
| QSFP cables | Both QSFP ports connected back-to-back for loopback testing |

---

## Part 1: Environment Setup

### 1.1 Vivado

Source Vivado before any build or programming step. Do **not** add this to `.bashrc` permanently — it modifies `PATH` and `LD_LIBRARY_PATH` in ways that can interfere with other toolchains on the machine.

Add this alias to `~/.bashrc` instead:

```bash
alias setup-vivado='source /tools/Xilinx/Vivado/2021.1/settings64.sh'
```

### 1.2 Conda

If conda is installed, disable auto-activation of the base environment to avoid interference:

```bash
conda config --set auto_activate_base false
```

---

## Part 2: CMAC License

The OpenNIC Shell uses the `cmac_usplus` IP (100G Ethernet for UltraScale+). This requires a proper license for bitstream generation. The default `Design_Linking` license included in the Vivado installation is **not sufficient** — bitstream generation will fail without a full node-locked license.

> **Warning**: Skipping this step will cause the build to fail at `write_bitstream` with:
> `ERROR: This design contains one or more cells for which bitstream generation is not permitted: cmac_port[0]...i_cmac_usplus_0_top (<encrypted cellview>)`

### 2.1 Get the License

1. Go to [xilinx.com/getlicense](https://www.xilinx.com/getlicense) and sign in with your AMD/Xilinx account.
2. Search for `100` (this shows all 100G Networking licenses).
3. Select the **UltraScale+** variant.
4. Choose license type **Node Locked** (not Floating — floating requires a license daemon).
5. Enter your machine's Host ID (MAC address):

```bash
ip link show | grep -v lo | grep "link/ether" | awk '{print $2}' | head -1 | tr -d ':' | tr 'a-z' 'A-Z'
```

6. Download the generated `.lic` file.

### 2.2 Install the License

Drop the `.lic` file into the Vivado core licenses directory:

```bash
cp ~/your_license.lic /tools/Xilinx/Vivado/2021.1/data/ip/core_licenses/
```

Vivado automatically picks up all `.lic` files in that directory — no environment variable or daemon needed for a node-locked license.

### 2.3 Verify the License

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

A successful result shows only `WARNING` lines about `cmac_an_lt` (expected) and no `ERROR` or "not permitted" messages.

---

## Part 3: Build OpenNIC Shell

### 3.1 Clone

```bash
cd ~/research
git clone https://github.com/Xilinx/open-nic-shell.git
```

### 3.2 Run the Build

The build script must be run from the `script/` subdirectory — it uses `[file normalize ..]` to locate the repo root relative to the working directory.

> **Critical**: Always delete the build directory before rebuilding with different parameters. The `-rebuild 1` flag only clears the Vivado project — it does **not** clear the IP cache (`vivado_ip/`). If the IP cache is stale, the QDMA IP will be built with the wrong configuration (wrong number of PCIe physical functions), and the resulting bitfile will produce fewer interfaces than expected. A full `rm -rf` is the only safe approach.

```bash
setup-vivado

# Remove any previous build for this tag first
rm -rf ~/research/open-nic-shell/build/au250_loopback_test

cd ~/research/open-nic-shell/script

nohup vivado -mode batch \
  -source build.tcl \
  -tclargs -board au250 -num_cmac_port 2 -num_phys_func 2 -tag loopback_test -impl 1 \
  > ~/research/open-nic-logs/build_au250_MM_DD_N.log 2>&1 &
```

Key build flags:

| Flag | Value | Notes |
|------|-------|-------|
| `-board` | `au250` | Alveo U250 |
| `-num_cmac_port` | `2` | Both QSFP ports active |
| `-num_phys_func` | `2` | Two PCIe physical functions → two host interfaces |
| `-tag` | any string | Names the build output subdirectory |
| `-impl 1` | required | Without this, implementation does not run and no bitfile is produced |

> **Note on `-num_qdma`**: Do **not** use `-num_qdma 2` on the au250. The au250 has only one physical PCIe connection to the host. `-num_qdma 2` requires two separate PCIe hard blocks (as on the au45n board) and will fail at synthesis with `module 'qdma_no_sriov_1' not found`. Use `-num_phys_func 2` instead, which creates two PCIe physical functions from the single QDMA — giving two independent host-visible interfaces.

Monitor progress:

```bash
tail -f ~/research/open-nic-logs/build_au250_MM_DD_N.log
```

Build time is approximately **4–6 hours**. When complete you will see:
```
INFO: [Common 17-206] Exiting Vivado
```
with no `Failed run` warnings above it.

The bitfile will be at:
```
~/research/open-nic-shell/build/au250_loopback_test/open_nic_shell/open_nic_shell.runs/impl_1/open_nic_shell.bit
```

---

## Part 4: Program the FPGA

### 4.1 Start the Hardware Server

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

Programming takes about 1–2 minutes. A successful run ends with:
```
INFO: [Common 17-206] Exiting Vivado
```

### 4.3 Reboot

> **Warning**: Do NOT use PCIe rescan as a substitute for rebooting after FPGA programming. The PCIe link state after a hot-reprogram is unstable — loading the driver against it will hang the system and require a hard reset.
>
> Always do a warm reboot (`sudo reboot`) after programming. A warm reboot keeps the FPGA powered so the bitfile is retained, while letting PCIe train cleanly from the OS side.

> **Warning**: A hard reset or power cycle erases the JTAG-loaded bitfile. The FPGA reverts to its factory flash image. If this happens, reprogram via JTAG and warm reboot again.

```bash
sudo reboot
```

After the system comes back up, verify both OpenNIC PCIe functions are present:

```bash
lspci | grep -i xilinx
# Expected:
# 17:00.0 Network controller: Xilinx Corporation Device 903f  <- PF0
# 17:00.1 Network controller: Xilinx Corporation Device 913f  <- PF1
#
# If you see "Serial controller" instead, the factory image loaded — reprogram and reboot.
# If you see only one entry (903f), the build was not clean — rebuild with rm -rf first.
```

---

## Part 5: Install the OpenNIC Driver

### 5.1 Clone and Build

```bash
cd ~/research
git clone https://github.com/Xilinx/open-nic-driver.git
cd open-nic-driver
make
```

> **Note**: The driver must be compiled against the currently running kernel. If the kernel version changes (e.g., after a system update and reboot), recompile with `make clean && make` before loading.

### 5.2 Load the Driver

```bash
sudo insmod onic.ko
dmesg | tail -30
```

With a 2-port build, expected dmesg output:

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

Two interfaces should appear — `ens4f0` (PF0, QSFP0) and `ens4f1` (PF1, QSFP1).

Verify both are up and have carrier:

```bash
ip link show | grep -E "onic|ens"
# On this machine the interfaces are ens4f0 and ens4f1 — names may differ on other setups
cat /sys/class/net/ens4f0/carrier   # expect: 1
cat /sys/class/net/ens4f1/carrier   # expect: 1
```

`carrier: 1` confirms the CMAC detected a physical signal on the QSFP port. If either shows `0`, check that the back-to-back cable is seated.

---

## Part 6: Loopback Test

With both QSFP ports connected back-to-back via a cable, packets sent from `ens4f0` travel:

```
ens4f0 → QDMA PF0 → CMAC0 TX → QSFP0 → cable → QSFP1 → CMAC1 RX → QDMA PF1 → ens4f1
```

### 6.1 Why a Network Namespace is Required

A simple `ping` between two IPs on the same host will fail even when the hardware path is working. When both interfaces belong to the same host, the Linux kernel recognizes that the destination IP is local and short-circuits the ICMP reply internally — the reply never travels through the FPGA or cable. This gives 100% packet loss despite the hardware being fully functional.

The fix is to move `ens4f1` into a separate **network namespace**. Namespaces give each interface its own isolated network stack with no shared routing. Traffic between the default namespace and `ns1` has no internal shortcut and must travel through the hardware.

### 6.2 Run the Test

```bash
# Create namespace and move ens4f1 into it
sudo ip netns add ns1
sudo ip link set ens4f1 netns ns1
sudo ip netns exec ns1 ip addr add 192.168.100.2/24 dev ens4f1
sudo ip netns exec ns1 ip link set ens4f1 up
sudo ip netns exec ns1 ip link set lo up

# Configure ens4f0 in the default namespace
sudo ip addr add 192.168.100.1/24 dev ens4f0

# Ping: packets must travel through QSFP0 → cable → QSFP1
ping -c 5 192.168.100.2 -I ens4f0
```

Expected output:
```
64 bytes from 192.168.100.2: icmp_seq=1 ttl=64 time=0.281 ms
64 bytes from 192.168.100.2: icmp_seq=2 ttl=64 time=0.208 ms
...
5 packets transmitted, 5 received, 0% packet loss
```

RTT of ~0.2ms is expected for a hardware loopback through the FPGA.

### 6.3 Clean Up

```bash
sudo ip netns del ns1
sudo ip addr flush dev ens4f0
```

---

## Troubleshooting

### Build fails at `write_bitstream` with CMAC license error
The `cmac_usplus` node-locked license is missing or incorrect. See [Part 2](#part-2-cmac-license). Make sure the license type is **Node Locked** (not Floating) and the Host ID matches the machine's MAC address.

### Synthesis fails with `module 'qdma_no_sriov_1' not found`
You used `-num_qdma 2`, which is not supported on the au250. The au250 has one PCIe connection to the host; two independent QDMA instances require two physical PCIe connections (only available on boards like the au45n). Use `-num_phys_func 2` instead.

### Only one interface appears after loading the driver (`lspci` shows only `17:00.0`)
The build was not fully clean. The QDMA IP was cached from a previous build with `-num_phys_func 1`. The `-rebuild 1` flag does not clear the IP cache. Delete the entire build directory and rebuild from scratch:
```bash
rm -rf ~/research/open-nic-shell/build/au250_loopback_test
```
Do not use `-rebuild 1`.

### `insmod: ERROR: could not insert module onic.ko: Invalid parameters`
The kernel version changed since the driver was compiled. Recompile:
```bash
cd ~/research/open-nic-driver && make clean && make
```

### Ping fails with `Destination Host Unreachable`
ARP is not resolving. Both interfaces must be in separate network namespaces — see [Part 6.1](#61-why-a-network-namespace-is-required). Without namespace isolation, the kernel short-circuits ARP replies internally and they never traverse the FPGA.

### Ping sends packets but receives no replies (100% packet loss, no errors)
ARP resolved but ICMP replies are being routed internally by the kernel — same root cause as above. Use the namespace approach from [Part 6.2](#62-run-the-test).

### After loading the driver, the system hangs and requires a hard reset
The FPGA was programmed via JTAG but the system was not warm rebooted before loading the driver. The PCIe state is unstable. Hard reset, reprogram the FPGA via JTAG, then `sudo reboot` before loading the driver.

### After hard reset, `lspci` shows "Serial controller" instead of "Network controller"
The hard reset erased the JTAG-loaded bitfile. The FPGA config is volatile SRAM and is cleared on power cycle. Reprogram via JTAG (Part 4) and warm reboot.
