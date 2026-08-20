# Porting to Ubuntu 24.04

Verifying the **base OpenNIC Shell + driver stack** — build, JTAG program, driver load, 2-port
loopback test — on Ubuntu 24.04 on `uno250`, past the
[OpenNIC Shell Setup Guide](OpenNIC-Shell-Setup-Guide)'s documented baseline (Ubuntu 20.04,
kernel 5.15.x). Does **not** cover the DPDK load-gen path or the graph-plugin bitstreams
themselves — see [Status](#status).

## What changed

| | Before | After |
|---|---|---|
| OS | Ubuntu 20.04 | Ubuntu 24.04.4 LTS |
| Kernel | 5.15.x | `7.0.0-28-generic` |
| Vivado | 2021.1 | 2021.1 (unchanged) |

No RTL, build-flag, or driver-source changes were needed. Vivado 2021.1 predates 24.04 by about
three years and was never on AMD's validated-OS list for it, but built and programmed the card
without issue.

## Result

Stock 2-port loopback build, JTAG-programmed, driver loaded, both ports up, ping through the
FPGA:
```
5 packets transmitted, 5 received, 0% packet loss
rtt min/avg/max/mdev = 0.125/0.186/0.235/0.037 ms
```
Same test as [Part 6](OpenNIC-Shell-Setup-Guide#part-6-loopback-test) of the setup guide, same
result shape, on 24.04.

## The one real blocker: `insmod` crashing the host

Loading a correctly-built, correctly-vermagic-matched `onic.ko` against a correctly-enumerated
2-PF card caused an immediate, reproducible kernel panic (`NULL pointer dereference`) right after
the master PF's MSI-X queue-vector setup, every time.

**Root cause:** [upstream's Known Issues](https://github.com/Xilinx/open-nic-driver#known-issues) —
*"DHCP clients may cause kernel panic after inserting the kernel module."* `uno250` runs
NetworkManager with no exclusion for onic-driven interfaces, so the instant `onic_probe()`
registers the new netdev, NetworkManager races to manage it — landing inside the driver's own
interrupt setup before it's finished.

**Fix:**
```bash
sudo tee /etc/NetworkManager/conf.d/99-unmanaged-onic.conf <<'EOF'
[keyfile]
unmanaged-devices=driver:onic;interface-name:onic*
EOF
sudo systemctl reload NetworkManager
```
Static config file — persists across reboots, no need to reapply. Scoped to onic-driven devices
only. Verify with `nmcli -f DEVICE,TYPE,STATE,CONNECTION device` (want `STATE=unmanaged` for the
onic interfaces). With this in place, `insmod` completes cleanly on both PFs.

## Steps

Identical to the [Shell Setup Guide](OpenNIC-Shell-Setup-Guide) Parts 3–6, with the
NetworkManager fix inserted before loading the driver:

1. **Build** (Part 3, unchanged) — `-board au250 -num_cmac_port 2 -num_phys_func 2 -tag
   loopback_test -impl 1`. Built clean, timing met (WNS +0.191 ns).
2. **Program + reboot** (Part 4, unchanged in method). Took a few program+reboot cycles to hold
   in this session — verify with `lspci -d 10ee: -v` (want two `Network controller` PFs, not
   `Serial controller`) before continuing rather than assuming one cycle is enough.
3. **Rebuild the driver for the new kernel** (Part 5.1) — `make clean && make` in
   `open-nic-driver/`, or let `load_driver.sh` auto-detect the `vermagic` mismatch.
4. **Apply the NetworkManager fix above**, then load the driver.
5. **Bring up links and test** (Part 6, unchanged). Note: interfaces came up as
   `enp23s0f0`/`enp23s0f1` this run, not `ens4f0`/`ens4f1` — same card, udev just picked a
   different predictable-naming scheme. Check with `ip -br link` rather than assuming names.

## Status

Verified on 24.04: Vivado synthesis, JTAG programming, driver build+load, CMAC link-up, loopback
ping — the full base shell datapath.

**Not yet re-verified on 24.04:**
- DPDK load-gen path ([DPDK Load-Generation Setup](DPDK-Load-Generation-Setup)) — separate
  pinned DPDK 20.11 + patched `dma_ip_drivers` PMD.
- The graph-plugin bitstreams (v3/v4,
  [Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide)). v4 also can't be fully
  capture-verified on `uno250` alone even once rebuilt: it egresses aggregated frames out CMAC
  port 1 to a downstream neighbor (C2H tied off), and `uno250` has no second 100G-capable NIC to
  act as that sink — CMAC TX/RX counters are the available local proxy check.

Done on `uno250` (single card, cheap to break/fix) before considering the same OS upgrade on
`octo250` (multi-FPGA, SONiC switch, driver pinned to a kernel-5.4-specific tag+patch — see
[OpenNIC on octo250](OpenNIC-on-octo250)) — the two fixes here (per-kernel driver rebuild, the
NetworkManager rule) are meant to de-risk that upgrade rather than being rediscovered live on the
multi-card rig.
