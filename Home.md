# OpenNIC Graph Plugin — Wiki

Extends the [OpenNIC Shell](https://github.com/Xilinx/open-nic-shell) with in-network graph data extraction: on RX/ingress, extract each IPv4 packet's fields, drop the original, aggregate many compact records into host-bound `0x88B5` frames via QDMA C2H.

**Status:** v3 (`version 0x03` — 32 B, 64-bit-aligned src/dst IPs for gmap/GraphBLAS, 4-bit protocol + `{ACK,RST,SYN,FIN}` flags, FloatingEncoder ports, 32-bit packet length; TTL dropped) — built (timing met, WNS +0.045 ns) and hardware-verified on Alveo U250 (2026-07-02): cocotb 10/10, HW field test 11/11 bit-exact, bulk 200/200 in-order, `drop_count=0`.
Prior **v2** (`version 0x02`, 16 B) was throughput-validated at ~100 GbE line rate (drop-free, 91:1) via DPDK — see [DPDK Load-Generation Setup](DPDK-Load-Generation-Setup).

## Pages

| Page | Description |
|------|-------------|
| [OpenNIC Shell Setup Guide](OpenNIC-Shell-Setup-Guide) | Build the default shell, install the driver, validate with a 2-port loopback test |
| [Graph Plugin Testing Guide](Graph-Plugin-Testing-Guide) | End-to-end: cocotb sim, build, bring-up, hardware aggregation + field-extraction tests |
| [Configuration Registers](Configuration-Registers) | `graph_v5` AXI-Lite register map: runtime MACs/IPs, `0x88B5` L2 vs UDP/IPv4 modes, `graph_regs.py` |
| [DPDK Load-Generation Setup](DPDK-Load-Generation-Setup) | Drive the plugin at 100 GbE line rate with DPDK + the patched Xilinx QDMA PMD, with measured results |
| [OpenNIC on octo250](OpenNIC-on-octo250) | 8× U250 bring-up over a SONiC switch: driver tag+patch, multi-card programming, VLAN config, diagnostics |
| [Porting to Ubuntu 24.04](Ubuntu-24.04-Port) | Verifying the shell + driver on 24.04 (`uno250`): the NetworkManager fix, what's still unverified |

## Hardware

- **Board**: Xilinx Alveo U250 (`xcvu13p-figd2104-2l-e`)
- **Machines**: `uno250` — single card, two ports back-to-back. `octo250` — 8× U250, one host, SONiC switch, kernel 5.4 (see [OpenNIC on octo250](OpenNIC-on-octo250))
- **Vivado**: 2021.1

## Repository Layout

```
open-nic-graph-plugin/
├── box_250mhz/          # User plugin logic (250 MHz clock domain)
├── box_322mhz/          # User plugin logic (322 MHz clock domain, CMAC side)
├── build_box_250mhz.tcl # Vivado build script for 250 MHz box
└── build_box_322mhz.tcl # Vivado build script for 322 MHz box
```
