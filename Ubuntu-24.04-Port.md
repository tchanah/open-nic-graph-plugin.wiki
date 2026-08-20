# Porting to Ubuntu 24.04

Verifying OpenNIC on Ubuntu 24.04 (`uno250`), past the
[Shell Setup Guide](OpenNIC-Shell-Setup-Guide)'s documented baseline (Ubuntu 20.04, kernel
5.15.x). No RTL, build-flag, or driver-source changes were needed — see [Fix](#fix) and
[Status](#status).

| | Before | After |
|---|---|---|
| OS | Ubuntu 20.04 | Ubuntu 24.04.4 LTS |
| Kernel | 5.15.x | `7.0.0-28-generic` |
| Vivado | 2021.1 | 2021.1 (unchanged) |

## Verified

**Base shell** (stock 2-port loopback build, Shell Setup Guide [Part 6](OpenNIC-Shell-Setup-Guide#part-6-loopback-test)):
```
5 packets transmitted, 5 received, 0% packet loss
```

**Graph plugin v3** (`test/run_fields_test.sh`, `run_graph_test.sh` — see
[Testing Guide](Graph-Plugin-Testing-Guide)), same methodology and result shape as the original
20.04 hardware verification:
```
Field test:  11/11 bit-exact
Bulk test:   200/200 in-order, drop_count=0, 5 frames (4×45 + 20-tail)
```
v4 shares this same extraction/aggregation logic (only the output transport differs — see the
[README](../blob/main/README.md)), so this is good evidence for v4 too, though v4 itself is
still unverified — see [Status](#status).

## Fix

`insmod onic.ko` on a correctly-programmed, correctly-enumerated card caused an immediate,
reproducible `NULL pointer dereference` panic, every time — right after the master PF's MSI-X
queue-vector setup. Root cause:
[upstream's Known Issues](https://github.com/Xilinx/open-nic-driver#known-issues) — NetworkManager
races the driver's `probe()` to auto-manage the newly-registered netdev. `uno250` had no
exclusion for onic-driven interfaces.
```bash
sudo tee /etc/NetworkManager/conf.d/99-unmanaged-onic.conf <<'EOF'
[keyfile]
unmanaged-devices=driver:onic;interface-name:onic*
EOF
sudo systemctl reload NetworkManager
```
Persists across reboots. Verify with `nmcli -f DEVICE,TYPE,STATE,CONNECTION device`
(`STATE=unmanaged` for onic interfaces). With this in place, `insmod` completes cleanly.

## Steps

Same as the [Shell Setup Guide](OpenNIC-Shell-Setup-Guide) Parts 3–6 / the
[Testing Guide](Graph-Plugin-Testing-Guide), with the NetworkManager fix applied before loading
the driver. Two other deltas to expect:
- **Program+reboot may take a couple of tries** — verify with `lspci -d 10ee: -v` (two `Network
  controller` PFs, not `Serial controller`) before continuing rather than assuming one cycle
  worked.
- **Interfaces may enumerate as `enp23s0f0`/`enp23s0f1`** rather than `ens4f0`/`ens4f1` — same
  card, udev picks a different predictable-naming scheme. Check with `ip -br link`.
- **Test scripts need scapy for root** (`sudo apt install python3-scapy`) — `sudo` uses root's
  Python, not the user's own packages.

## Status

**Verified:** Vivado synthesis, JTAG programming, driver build+load, CMAC link-up, base loopback
ping, graph plugin v3 field + bulk correctness.

**Not yet verified:**
- DPDK load-gen path ([DPDK Load-Generation Setup](DPDK-Load-Generation-Setup)) — separate
  pinned DPDK 20.11 + patched `dma_ip_drivers` PMD.
- v4's bump-in-wire topology — egresses out CMAC port 1 to a downstream neighbor (C2H tied off);
  `uno250` has no second 100G-capable NIC to act as that sink, so this needs `octo250` or a
  borrowed NIC. CMAC TX/RX counters are the available local proxy check.
- Throughput/line-rate at scale — this confirms correctness, not the ~100 Mpps drop-free numbers
  from the original 20.04 validation.
- `octo250` itself — multi-FPGA, SONiC switch, driver pinned to a kernel-5.4-specific tag+patch
  (see [OpenNIC on octo250](OpenNIC-on-octo250)). Deliberately deferred until proven on `uno250`
  first; the fixes above are meant to de-risk that upgrade, not replace testing it directly.
