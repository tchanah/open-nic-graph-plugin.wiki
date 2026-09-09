# Configuration Registers (`graph_v5`)

`graph_v5` moves the egress MACs from the bitstream into AXI-Lite registers and adds a second egress mode: a routable **UDP/IPv4** frame instead of the custom `0x88B5` one.
Retargeting the sink, or switching L2 → L3, is now a register write, not a rebuild.

## Register map

BAR2 + `0x100000` (`C_BOX0_BASE_ADDR`, the 250 MHz box) + channel 0.

| Offset | Name | Access | Contents |
|---|---|---|---|
| `0x00` | `ID` | RO | `0x47500001` — magic; anything else means wrong offset or no plugin |
| `0x04` | `SCRATCH` | RW | read/write test, no hardware effect |
| `0x08` | `MODE` | RW | bit 0: `0` = `0x88B5` L2, `1` = UDP/IPv4 |
| `0x10` | `DST_MAC_LO` | RW | dst MAC `[31:0]` |
| `0x14` | `DST_MAC_HI` | RW | dst MAC `[47:32]` |
| `0x18` | `SRC_MAC_LO` | RW | src MAC `[31:0]` |
| `0x1C` | `SRC_MAC_HI` | RW | src MAC `[47:32]` |
| `0x20` | `DST_IP` | RW | IP mode only |
| `0x24` | `SRC_IP` | RW | IP mode only |
| `0x28` | `UDP` | RW | `{sport[31:16], dport[15:0]}`, IP mode only |

**Reset defaults** match the v4 baked-in values: mode `0`, dst `00:0a:35:a8:97:d2`, src `02:aa:bb:cc:dd:ee`. IP fields reset to zero — set before selecting mode 1.

## Host tool

`test/graph_regs.py` mmaps BAR2 through sysfs, same method as `cmac_status.py`. Card must be bound to `onic` (or `echo 1 > /sys/bus/pci/devices/<bdf>/enable`) or every read returns `0xFFFFFFFF`.

```bash
sudo ./graph_regs.py 0000:81:00.0 dump
sudo ./graph_regs.py 0000:81:00.0 set-mode 1                    # 0 = 0x88B5 L2, 1 = UDP/IP
sudo ./graph_regs.py 0000:81:00.0 set-dst-mac 00:0a:35:26:f4:7c # L2 sink, or IP gateway
sudo ./graph_regs.py 0000:81:00.0 set-src-mac 00:0a:35:bf:e7:20 # the EGRESS port (f1)
sudo ./graph_regs.py 0000:81:00.0 set-dst-ip 10.2.0.1
sudo ./graph_regs.py 0000:81:00.0 set-src-ip 10.0.0.9
sudo ./graph_regs.py 0000:81:00.0 set-udp 49152 8199
```

Replaces the "pin the sink MAC after every driver reload" dance — read the sink's live MAC and write it here instead.

## The two egress modes

Same 18-byte status descriptor and 32-byte records; only the prefix differs.

| | mode 0 — `0x88B5` L2 | mode 1 — UDP/IPv4 |
|---|---|---|
| EtherType | `0x88B5` | `0x0800` |
| Prefix | 32 B | 64 B |
| Descriptor at | 14–31 | 42–59 (+ 4 B pad to 63) |
| Records start | byte 32 | byte 64 |
| Max records **K** | 45 | **44** |
| Full frame | 1472 B | 1472 B |
| Routable | no — L2 only | yes |

Mode 0 is byte-identical to v4 — existing tools and capture filters are unaffected.

### Mode 1 frame layout

| Bytes | Field |
|---|---|
| 0–13 | Ethernet: dst MAC (gateway), src MAC, EtherType `0x0800` |
| 14–33 | IPv4: `0x45`, DSCP 0, total length, ID 0, no frag, TTL 64, proto 17, checksum, src IP, dst IP |
| 34–41 | UDP: sport, dport, length, **checksum 0 (disabled)** |
| 42–59 | status descriptor — record count, `drop_count`, `frame_seq`, flags, `version` |
| 60–63 | pad, keeps records 32 B aligned |
| 64+ | record *k* at `64 + 32k`, `K ≤ 44` |

The IP header checksum is `~fold(constant + total_length)` — everything but length is fixed, so it's one adder, not a full header sum. UDP checksum is left at zero (legal, means "not computed").

`K` drops from 45 to 44 because the prefix grew by 32 B and the frame must stay under a 1500 B MTU. A 45-record frame in IP mode would mean `cfg_mode` reached the header builder but not the FIFO-pop guard.

## L3 delivery needs the gateway MAC, not the target's

The FPGA cannot ARP. In mode 1, `DST_MAC` must be the **next-hop router's** MAC while `DST_IP` is the final target — same as a host's IP stack would put on the wire, with the router forwarding on IP. Setting `DST_MAC` to the target's own MAC only works if it's on the same L2 segment, in which case mode 0 would have done.

## Gotchas

**Registers reset on every driver load.** `insmod` asserts `aresetn`, returning all config to the reset defaults above. Reconfigure after every load, not just after programming.

**Src MAC must be the egress port's (`f1`), not the ingress port's (`f0`).** Stamping egress frames with the ingress MAC makes the switch learn that address on the wrong port, so injected frames get unicast straight to `f1` and the plugin never sees them. Tell: `cmac_pktcount.py` shows `CMAC0 RX=1, CMAC1 RX=99` for 100 injected — the first frame floods through, the plugin's own reply poisons the table, the rest are lost.

**`cfg_dirty` clears on CDC capture, not transfer completion.** `xpm_cdc_handshake` samples `src_in` when `src_send` asserts. Clearing on completion instead loses a write that lands mid-transfer — the older transfer completes, clears the flag, and the new value never crosses. Only bites under back-to-back writes (cocotb writes 8 registers ns apart); real PCIe writes are µs apart, so hardware would never show it.

**`tcpdump` mis-decodes UDP port 8199** as `BCM-LI-SHIM` and prints `(invalid)` — a dissector artifact, not a malformed packet. `[no cksum]` on the UDP line is the intended disabled checksum.

## Validation

Simulation: 12/12 cocotb, including register R/W and a byte-exact IP-mode frame check.

Hardware, 3-card A → B → C pipeline on octo250 (2026-09-09):

| test | result |
|---|---|
| `ID` / scratch R/W | `0x47500001`, `0xdeadbeef` round-trip |
| mode 0, dst MAC set at runtime | **200/200 records**, in-order, `drop_count=0`, 5 frames (4×45 + 20) |
| mode 1 | **200 records as 4×44 + 24**, IPv4 checksum accepted by `tcpdump`, descriptor and records exact |

Mode 0 is the load-bearing run: C's MAC is randomised fresh by the driver load and exists nowhere in the bitstream, so frames arrived only because the register write reached the datapath.
