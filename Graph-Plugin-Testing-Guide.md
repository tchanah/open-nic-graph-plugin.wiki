# Graph Plugin Testing Guide

End-to-end testing of the **graph aggregator plugin** — simulation, build,
bring-up, and hardware functional tests. Assumes the base OpenNIC Shell
environment (Vivado, CMAC license, driver) from the
[OpenNIC Shell Setup Guide](OpenNIC-Shell-Setup-Guide) is already working.

This is the living guide; it tracks the current implementation. **Current record
format: v2** (descriptor `version = 0x02`). Per-script detail lives in the repo
READMEs (`box_250mhz/tb/README.md`, `test/README.md`).

## What the plugin does

Implements steps 1–2 of the Anonymized Network Sensing Graph Challenge on the
**RX / ingress path** of `box_250mhz`: extract each IPv4 packet's fields, drop
the original, and pack many compact records into one host-bound frame.

```
network → CMAC RX → extract → aggregate → QDMA C2H → host (EtherType 0x88B5)
```

TX path (host→network) and `box_322mhz` stay pass-through.

### v2 record (16 B per IPv4 packet)

```
srcIP(4) dstIP(4) | ports(3) | proto(1) TTL(1) totalLen(2 BE) tcpFlags(1)
ports = two 12-bit FloatingEncoder codes packed:
  byte8 = src[11:4]   byte9 = {src[3:0],dst[11:8]}   byte10 = dst[7:0]
```

- **FloatingEncoder:** `value = mantissa(10b) << (exp(2b)*2)` — exact for ports
  **0–1023**, floored above (lossy for registered/ephemeral ports).
- Always valid (any IHL): srcIP, dstIP, proto, TTL, totalLen.
- Ports zeroed unless `IHL==5 & proto∈{TCP,UDP}`; `tcpFlags` zeroed unless `IHL==5 & TCP`.
- Non-IPv4 (ARP/IPv6/VLAN) → no record.

### Output frame (host-bound, EtherType 0x88B5)

```
bytes 0..13  Eth header        bytes 14..15  record count K (BE)
bytes 16..19 drop_count (BE)   bytes 20..23  frame_seq (BE)
byte 24      flags (bit0 partial/timeout, bit1 drops seen)
byte 25      version (0x02)    bytes 26..31  reserved
bytes 32..   K × 16-byte records   (K ≤ 91, full frame = 1488 B)
```

A frame flushes at **91 records** (full) or after an **idle timeout** (partial).

---

## Part 1: Simulation (cocotb) — run first

No FPGA needed; fast iteration loop on Icarus. One-time deps:
`sudo apt install iverilog` and `pip3 install --user 'cocotb<2.0' cocotbext-axi scapy`.

```bash
cd ~/research/open-nic-graph-plugin/box_250mhz/tb
make                 # build + run all tests   (make clean to reset)
```

**Expect `TESTS=5 PASS=5`** — TX pass-through + 200-packet aggregation (byte-exact
vs the v2 golden model, across idle/backpressure combos) + ARP/ICMP filtering.
Test packets vary TTL/flags and span ports below/above 1023.

---

## Part 2: Build the bitfile

Built in the **open-nic-shell** tree, which consumes the plugin via
`-user_plugin` (shell stays unmodified). One time, ~4–6 h:

```bash
setup-vivado && cd ~/research/open-nic-shell/script
rm -rf ~/research/open-nic-shell/build/au250_graph_v2
nohup vivado -mode batch -source build.tcl \
  -tclargs -board au250 -num_cmac_port 2 -num_phys_func 2 \
           -tag graph_v2 -impl 1 \
           -user_plugin /home/chettige/research/open-nic-graph-plugin \
  > ~/research/open-nic-logs/build_graph_v2.log 2>&1 &
```

Bitfile: `build/au250_graph_v2/open_nic_shell/open_nic_shell.runs/impl_1/open_nic_shell.bit`.

> **Timing:** the build fails timing (WNS ≈ −0.18 ns), but **every violating path
> is stock QDMA**, not the plugin — it holds at nominal on hardware. If records
> ever come back garbled, pipeline the `fifo→frame_buf` read and rebuild.

---

## Part 3: Program & bring up

```bash
setup-vivado && cd ~/research/open-nic-graph-plugin/test
./program_fpga.sh            # defaults to the au250_graph_v2 bitfile
sudo reboot                  # WARM reboot only — never PCIe rescan or hard reset
# after reboot:
~/research/open-nic-logs/load_driver.sh
sudo pip3 install scapy      # once (tests run as root)
```

Confirm both interfaces (`ens4f0`/PF0/QSFP0, `ens4f1`/PF1/QSFP1) are up with
carrier (see Setup Guide Part 5). Programming/reboot warnings (no PCIe rescan;
hard reset erases the bitfile) are in the Setup Guide Part 4.

> The old ICMP `loopback_test.sh` does **not** work with this bitfile — the plugin
> consumes every IPv4 packet on RX, so ping gets no echo reply. Use `test/`.

---

## Part 4: Hardware functional tests

Both scripts ns-isolate `ens4f1` (so the kernel can't short-circuit the two local
interfaces), capture the `0x88B5` frames, and verify.

### 4.1 Bulk aggregation

```bash
sudo ./run_graph_test.sh ens4f0 ens4f1 200
```
Injects 200 known IPv4 packets, confirms every 5-tuple appears in order.
**Pass:** all matched, `drop_count=0`, `version=2`, contiguous `frame_seq`.

### 4.2 Field extraction (flags / length / TTL)

```bash
sudo ./run_fields_test.sh ens4f0 ens4f1
```
Injects a small varied set — TCP flags S/SA/A/FA/PA/R/FPU/none, lengths 28–1440
(crossing the 256-byte boundary), TTL 1–255, UDP/ICMP — and checks each record's
`tcpFlags / totalLen / TTL / ports` field-by-field (records map back by unique
src IP, so a mismatch names the offending field).
**Pass:** `PASS: all 11 field-test packets extracted correctly.`

### 4.3 Inspect captured frames

```bash
sudo ./graph_dump.py -f /tmp/graph_agg.pcap -v   # decodes ports + shows ttl/len/flags
sudo ./graph_dump.py -f /tmp/graph_agg.pcap       # one-line summary per frame
```

---

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `only X/N matched … garbled records` | Setup-timing path biting (unlikely — violations are stock QDMA). Pipeline the `fifo→frame_buf` read + rebuild. |
| `WARN: drop_count=N` | Record FIFO overflowed (rate too high). Functional match may still pass. |
| `frame_seq gap` | A whole frame lost on the C2H/host path, not in the FPGA. |
| `no 0x88B5 frames found` | Plugin not emitting — check programming, carrier, driver, warm reboot. |
| `bad version` / wrong fields | Bitfile/host-script version mismatch — rebuild or update `test/`. |
| scapy kerberos/smb load errors | **Harmless** (crypto version); Ether/IP/TCP/UDP work. |
| System hangs after `insmod` | Programmed but not warm-rebooted first → unstable PCIe. Hard reset, reprogram, `sudo reboot`, then load driver. |
