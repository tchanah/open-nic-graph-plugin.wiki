# OpenNIC Graph Plugin — Wiki

Welcome to the wiki for the OpenNIC Graph Plugin project. This plugin extends the [OpenNIC Shell](https://github.com/Xilinx/open-nic-shell) with in-network graph data extraction for the graph challenge workload: on the RX/ingress path it extracts each IPv4 packet's fields, drops the original, and aggregates many compact records into host-bound `0x88B5` frames via QDMA C2H.

**Status:** v2 (record `version 0x02` — adds TTL, total length, TCP flags, with FloatingEncoder-compressed ports) — built and hardware-verified on Alveo U250. **Throughput validated:** runs at ~100 GbE line rate (drop-free, 91:1 aggregation) via DPDK at realistic packet sizes — see the [DPDK Load-Generation Setup](DPDK-Load-Generation-Setup).

## Pages

| Page | Description |
|------|-------------|
| [OpenNIC Shell Setup Guide](OpenNIC-Shell-Setup-Guide) | Full guide: building the default OpenNIC Shell, installing the driver, and validating with a 2-port loopback test on Xilinx Alveo U250 |
| [Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide) | Testing the graph plugin end-to-end: cocotb simulation, build, bring-up, and the hardware aggregation + field-extraction tests |
| [DPDK Load-Generation Setup](DPDK-Load-Generation-Setup) | Reproducible build + procedure to drive the plugin at 100 GbE line rate with DPDK + the Xilinx QDMA PMD (patched for OpenNIC), with the measured bandwidth-vs-size results |

## Hardware

- **Board**: Xilinx Alveo U250 (`xcvu13p-figd2104-2l-e`)
- **Machine**: `uno250`
- **Vivado**: 2021.1

## Repository Layout

```
open-nic-graph-plugin/
├── box_250mhz/          # User plugin logic (250 MHz clock domain)
├── box_322mhz/          # User plugin logic (322 MHz clock domain, CMAC side)
├── build_box_250mhz.tcl # Vivado build script for 250 MHz box
└── build_box_322mhz.tcl # Vivado build script for 322 MHz box
```
