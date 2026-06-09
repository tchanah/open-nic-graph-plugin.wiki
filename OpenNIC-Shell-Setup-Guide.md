# OpenNIC Shell Setup Guide

This page documents the full process of building the default [OpenNIC Shell](https://github.com/Xilinx/open-nic-shell), installing the [OpenNIC driver](https://github.com/Xilinx/open-nic-driver), and validating the setup with a 2-port loopback test on a Xilinx Alveo U250.

## System Requirements

| Component | Details |
|-----------|---------|
| Board | Xilinx Alveo U250 |
| Machine | `uno250` |
| Vivado | 2021.1 (at `/tools/Xilinx/Vivado/2021.1/`) |
| OS | Ubuntu 20.04, kernel 5.15.x |
| Disk | Use `/tools/` for build output (400+ GB free). `/home/` has limited space and Vivado builds can consume 15–20 GB of intermediates. |
| QSFP cables | Two QSFP ports connected back-to-back for loopback testing |

---

## Part 1: Environment Setup

### 1.1 Vivado

Source Vivado before any build or programming step. Do **not** add this to `.bashrc` permanently — it modifies `PATH` and `LD_LIBRARY_PATH` in ways that can interfere with other toolchains on the machine.

Add this alias to `~/.bashrc` instead:

```bash
alias setup-vivado='source /tools/Xilinx/Vivado/2021.1/settings64.sh'
```

Then activate it per session:

```bash
setup-vivado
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
2. Search for `100` (This will show all 100G Networking licenses).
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
cd open-nic-shell
```

### 3.2 Prepare Build Output Directory

The build generates 15–20 GB of intermediates. Redirect output to `/tools/` to avoid filling `/home/`:

```bash
sudo mkdir -p /tools/opennic-build
sudo chown $USER:$USER /tools/opennic-build
ln -s /tools/opennic-build ~/research/open-nic-shell/build
```

> **Note**: If `~/research/open-nic-shell/build/` already exists as a real directory, the `ln -s` will create the symlink inside it rather than replacing it. In that case, delete the directory first: `rm -rf ~/research/open-nic-shell/build` before running `ln -s`.

### 3.3 Run the Build

The build script must be run from the `script/` subdirectory — it uses `[file normalize ..]` to locate the repo root relative to the working directory.

For a 2-port build (required for loopback testing):

```bash
#setup-vivado
cd ~/research/open-nic-shell/script

nohup vivado -mode batch \
  -source build.tcl \
  -tclargs -board au250 -num_cmac_port 2 -tag loopback_test -impl 1 \
  > /tools/opennic-build/build_au250.log 2>&1 &
```

Key build flags:

| Flag | Value | Notes |
|------|-------|-------|
| `-board` | `au250` | Alveo U250 |
| `-num_cmac_port` | `2` | Both QSFP ports active for loopback testing |
| `-tag` | any string | Names the output subdirectory |
| `-impl 1` | required | Without this, implementation does not run and no bitfile is produced |

Monitor progress:

```bash
tail -f /tools/opennic-build/build_au250.log
```

Build time is approximately **4–6 hours**. When complete you will see:
```
INFO: [Common 17-206] Exiting Vivado
```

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
# Update the path to match your build tag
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

> **Warning**: Do NOT use PCIe rescan (`echo 1 > /sys/bus/pci/devices/.../remove` + rescan) as a substitute for rebooting after FPGA programming. The PCIe link state after a hot-reprogram is unstable and loading the driver against it will hang the system, requiring a hard reset.
>
> Always do a warm reboot (`sudo reboot`) after programming. A warm reboot keeps the FPGA powered so the bitfile is retained, while also allowing PCIe to train cleanly from the OS side.

> **Warning**: A hard reset or power cycle will erase the JTAG-loaded bitfile. The FPGA will revert to its factory flash image. If this happens, reprogram via JTAG and warm reboot again.

```bash
sudo reboot
```

After the system comes back up, verify the OpenNIC device is present:

```bash
lspci | grep -i xilinx
# Expected: Network controller: Xilinx Corporation Device 903f
# (NOT "Serial controller" — that indicates the factory image loaded instead)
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
dmesg | tail -20
```

Expected output in dmesg:
```
onic 0000:17:00.0: Setup IRQ vector ...
onic 0000:17:00.0 ens4: TX queue 0, ring count 4096 ...
onic 0000:17:00.0 ens5: TX queue 0, ring count 4096 ...
IPv6: ADDRCONF(NETDEV_CHANGE): ens4: link becomes ready
IPv6: ADDRCONF(NETDEV_CHANGE): ens5: link becomes ready
```

Two interfaces should appear — one per CMAC port.

---

## Part 6: Loopback Test

With both QSFP ports connected back-to-back via a cable:

```bash
# Assign IPs to both interfaces (replace ens4/ens5 with actual names from dmesg)
sudo ip addr add 192.168.100.1/24 dev ens4
sudo ip addr add 192.168.100.2/24 dev ens5

# Test: packets go out ens4 → QSFP0 → cable → QSFP1 → ens5 → back
ping -c 5 192.168.100.2 -I ens4
```

Successful ping confirms the full pipeline:
- Host → QDMA → OpenNIC Shell → CMAC TX → physical cable → CMAC RX → OpenNIC Shell → QDMA → Host

---

## Troubleshooting

### Build fails at `write_bitstream` with CMAC license error
The `cmac_usplus` node-locked license is missing or incorrect. See [Part 2](#part-2-cmac-license). Make sure the license type is **Node Locked** (not Floating) and the Host ID matches the machine's MAC address.

### `insmod: ERROR: could not insert module onic.ko: Invalid parameters`
The kernel version changed since the driver was compiled. Recompile:
```bash
cd ~/research/open-nic-driver && make clean && make
```

### After loading the driver, the system hangs and requires a hard reset
The FPGA was programmed via JTAG but the system was not warm rebooted before loading the driver. The PCIe state is unstable. Hard reset, reprogram the FPGA via JTAG, then `sudo reboot` before loading the driver.

### After hard reset, `lspci` shows "Serial controller" instead of "Network controller"
The hard reset erased the JTAG-loaded bitfile. Reprogram via JTAG (Part 4) and warm reboot.

### `/tmp/program_fpga.tcl` is missing after reboot
`/tmp` is cleared on every reboot. Recreate the file from Part 4.2 before programming.
