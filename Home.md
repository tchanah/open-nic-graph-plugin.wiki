# OpenNIC Graph Plugin — Wiki

Welcome to the wiki for the OpenNIC Graph Plugin project. This plugin extends the [OpenNIC Shell](https://github.com/Xilinx/open-nic-shell) with in-network graph data extraction for the graph challenge workload.

## Pages

| Page | Description |
|------|-------------|
| [OpenNIC Shell Setup Guide](OpenNIC-Shell-Setup-Guide) | Full guide: building the default OpenNIC Shell, installing the driver, and validating with a 2-port loopback test on Xilinx Alveo U250 |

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
