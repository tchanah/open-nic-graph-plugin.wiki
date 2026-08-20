# OpenNIC Graph Plugin — Wiki

Welcome to the wiki for the OpenNIC Graph Plugin project. This plugin extends the [OpenNIC Shell](https://github.com/Xilinx/open-nic-shell) with in-network graph data extraction for the graph challenge workload: on the RX/ingress path it extracts each IPv4 packet's fields, drops the original, and aggregates many compact records into host-bound `0x88B5` frames via QDMA C2H.

**Status:** v3 (record `version 0x03` — 32 B, 64-bit-aligned src/dst IPs for gmap/GraphBLAS, 4-bit protocol + `{ACK,RST,SYN,FIN}` flag codes, FloatingEncoder ports, 32-bit packet length; TTL dropped) — **built (timing met, WNS +0.045 ns) and hardware-verified on Alveo U250 (2026-07-02)**: cocotb 10/10, HW field test 11/11 bit-exact, bulk 200/200 in-order with `drop_count=0`. The prior **v2** (`version 0x02`, 16 B) was throughput-validated at ~100 GbE line rate (drop-free, 91:1 aggregation) via DPDK — see the [DPDK Load-Generation Setup](DPDK-Load-Generation-Setup).

## Pages

| Page | Description |
|------|-------------|
| [OpenNIC Shell Setup Guide](OpenNIC-Shell-Setup-Guide) | Full guide: building the default OpenNIC Shell, installing the driver, and validating with a 2-port loopback test on Xilinx Alveo U250 |
| [Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide) | Testing the graph plugin end-to-end: cocotb simulation, build, bring-up, and the hardware aggregation + field-extraction tests |
| [DPDK Load-Generation Setup](DPDK-Load-Generation-Setup) | Reproducible build + procedure to drive the plugin at 100 GbE line rate with DPDK + the Xilinx QDMA PMD (patched for OpenNIC), with the measured bandwidth-vs-size results |
| [OpenNIC on octo250](OpenNIC-on-octo250) | Multi-FPGA bring-up + testing on the 8× U250 `octo250` host through a SONiC switch: driver tag+patch (kernel 5.4, RS-FEC, factory-card crash fix), multi-card programming, the SONiC L2/VLAN config, and the octo250 diagnostic tools |
| [Porting to Ubuntu 24.04](Ubuntu-24.04-Port) | Verifying the base OpenNIC Shell + driver stack on Ubuntu 24.04 (`uno250`): the NetworkManager/DHCP race that crashed `insmod`, the fix, and what's still unverified (DPDK, the graph-plugin bitstreams) |

## Hardware

- **Board**: Xilinx Alveo U250 (`xcvu13p-figd2104-2l-e`)
- **Machines**:
  - `uno250` — single U250, two ports cabled back-to-back (original bring-up)
  - `octo250` — 8× U250 on one host, all QSFP ports to a SONiC switch; kernel 5.4 (see [OpenNIC on octo250](OpenNIC-on-octo250))
- **Vivado**: 2021.1

## Repository Layout

```
open-nic-graph-plugin/
├── box_250mhz/          # User plugin logic (250 MHz clock domain)
├── box_322mhz/          # User plugin logic (322 MHz clock domain, CMAC side)
├── build_box_250mhz.tcl # Vivado build script for 250 MHz box
└── build_box_322mhz.tcl # Vivado build script for 322 MHz box
```
