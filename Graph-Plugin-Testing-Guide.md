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

**Expect `TESTS=10 PASS=10`** — TX pass-through + 200-packet aggregation (byte-exact
vs the v2 golden model, across idle/backpressure combos) + ARP/ICMP filtering +
the line-rate drop-path and sustained-throughput tests below.
Test packets vary TTL/flags and span ports below/above 1023.

### Throughput / drop-path validation

The plugin is built to run **at line rate** (512b × 250 MHz = 128 Gb/s). Two things
matter: (a) the record-FIFO **`drop_count`** accounting is correct when overwhelmed,
and (b) the extract/aggregate datapath actually *sustains* real 100GbE traffic
drop-free. Two cocotb tests cover both **without any FPGA**.

**`run_test_overflow` — drop accounting.** A record is dropped (and counted) only
when one arrives while the 512-deep FIFO is full, which needs the C2H drain to fall
behind. This test pushes 2000 min-size IPv4 packets **back-to-back (1 record/cycle)**
while starving the C2H sink (ready 1-in-16) so the FIFO overflows, then asserts:

- **conservation** — `delivered_records + drop_count == sent` (the counter is exact,
  neither over- nor under-counting),
- `drop_count > 0` (overflow really happened) and the drops-seen flag tracks it,
- delivered records are an **in-order, bit-exact subsequence** of the golden set (the
  FIFO preserves order; overflow only removes records, never corrupts them).

**`run_test_sustained` ×4 — datapath throughput against an *ideal* sink.** With the
C2H sink never stalled, the only thing that can drop a record is the aggregator's own
overhead — records pop from the FIFO only during `ST_FILL`, so each frame has a fixed
no-pop gap (`ST_PREP` + `ST_DRAIN`). Because the aggregator emits **one 16-byte record
per packet regardless of size**, an S-byte packet still occupies `ceil(S/64)` beats, so
the record rate is `1 / ceil(S/64)` per cycle. That puts the **break-even at the
single-beat (min-size) boundary**, confirmed empirically:

| Case | Packet | Input rate | Result |
|------|--------|-----------|--------|
| `min64_ifg`  | 64 B + IFG (real 100GbE min-size) | ~0.6 rec/cyc | **0 drops** ✅ |
| `min64_full` | 64 B, gap-free (harder than the wire) | 1.0 rec/cyc | drops (intrinsic ceiling) |
| `pkt128`     | 128 B (2 beats), gap-free | 0.5 rec/cyc | **0 drops**, byte-exact |
| `pkt256`     | 256 B (4 beats), gap-free | 0.25 rec/cyc | **0 drops**, byte-exact |

Takeaway: **the datapath sustains real 100GbE line rate drop-free**, including min-size
once the Ethernet inter-frame gap is accounted for; any payload-bearing packet (≥2
beats) halves the record rate or better and drains with large margin. Only a *gap-free*
flood of true min-size frames — harder than the wire can deliver — outruns the drain,
and even then `drop_count` stays exact.

> **Why this is a *sim* test, not "replay a huge pcap at line rate from the host":**
> the plugin is on the **RX/ingress** path, so the only traffic source in our
> back-to-back loopback is the host (`H2C → QSFP1 TX → cable → QSFP0 RX`). The host
> **cannot** source 128 Gb/s with scapy + the onic kernel driver (`sendp` ≈ <1 Gb/s).
> The reference design (Han et al., arXiv 2409.07374) reached ~95 Gb/s only with
> **DPDK** feeding an FPGA in pass-through, replaying ~512 B-avg CAIDA traces — and
> even they never empirically stress the overflow path. The **DPDK high-rate path is
> now implemented** ([Part 5](#part-5-dpdk-high-rate-load-test) — line rate at ≥512 B,
> drop-free). The one remaining hardware follow-on (single U250, no second FPGA) is an
> **in-FPGA AXI-Stream packet generator** muxed into the aggregator RX input to force
> true-128 Gb/s **min-size** overflow on silicon — the only regime the host feed can't
> reach.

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

## Part 5: DPDK high-rate load test

The functional tests (Part 4) use scapy and top out far below line rate. To drive
the plugin at **100 GbE line rate** on hardware — and to replay arbitrary datasets
with **no FPGA rebuild** — feed QDMA H2C with **DPDK + the Xilinx QDMA PMD** (the
approach of Han et al., arXiv 2409.07374). Both PFs are DPDK-owned; the two QSFP
ports are cabled back-to-back, so one U250 is sender *and* receiver:

```
pktgen TX (PF0) → CMAC0 → QSFP0 ==loop== QSFP1 → CMAC1 RX
   → graph plugin (extract+aggregate) → QDMA C2H → PF1 RX (pktgen)
```

**Full reproducible build + run procedure** (deps, DPDK + patched PMD, pktgen,
`pcimem` register init, every gotcha) is on its own page:
**[DPDK Load-Generation Setup](DPDK-Load-Generation-Setup)** (helper:
`test/onic_dpdk_reinit.sh`; terse repo copy: `test/DPDK_LOADGEN.md`). The stock QDMA
PMD does **not** work — OpenNIC needs the `Xilinx/open-nic-dpdk` patch set (H2C/C2H
descriptor adaptation) plus manual steering/CMAC-enable register writes that `onic`
normally does.

### 5.1 Bandwidth vs packet size (measured 2026-06-26, single U250)

pktgen built-in generator (`set 0 size N`), single H2C queue. Every size:
aggregation **exactly 91:1**, `Errors 0/0`, `drop_count=0` — the plugin
extracts+aggregates **at line rate, drop-free**.

| Packet size | Max Tx (Mpps) | Throughput (L2) | Limited by |
|-------------|---------------|-----------------|------------|
| 64 B (pcap replay) | 33.0 | ~17 Gbps | host packet-rate |
| 128 B | 44.8 | ~46 Gbps | host packet-rate (~44.8 Mpps gen ceiling) |
| 512 B | 23.9 | **~98 Gbps** | **line rate** |
| 1024 B | 12.2 | **~99.6 Gbps** | **line rate** |
| 1500 B | 8.38 | **~100 Gbps** | **line rate** |

**Crossover ≈ 260 B:** packets ≥ ~260 B saturate the 100 G CMAC; smaller ones are
host **feed-rate** (descriptor-rate) limited at ~44.8 Mpps. So small-packet shortfall
is a host limit, not the plugin (sim Part 1 already clears the datapath to line rate).
At the paper's **512 B we reach ~98 Gbps** (vs their ~94). The only way to push true
**min-size** at line rate is the in-FPGA generator follow-on.

### 5.2 Replay a real trace

Raw-IP (`DLT_RAW`) captures must be Ethernet-encapsulated first
(`test/pcap_prep.py`), then assigned to a pktgen port with `-s 0:<slice.pcap>`.
A small slice is enough — pktgen loops it. Verified: the 60 GB
anonymized-scan trace replayed end-to-end, records bit-exact, `drop_count=0`.
Capture the returned `0x88B5` frames (pktgen `enable 1 capture`) and decode with
`graph_dump.py` / `graph_pcap_verify.py`.

### 5.3 Functional reality check (no DPDK)

`test/run_pcap_test.sh` replays an encapsulated slice over the **onic kernel driver**
(scapy rate) and verifies records vs the sent pcap — use it to confirm a new dataset
extracts correctly before the DPDK rate run.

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
| DPDK: first pktgen run loops, next run shows no Port-1 RX | vfio reset on app exit wiped OpenNIC's steering/CMAC regs. Re-run `test/onic_dpdk_reinit.sh` before **every** launch. |
| DPDK: TX climbs but Port-1 RX stays 0 | Steering not programmed (or stock unpatched PMD). Apply the `open-nic-dpdk` patches + run the `pcimem` init; see `test/DPDK_LOADGEN.md`. |
| `pcimem` readback `0xFFFFFFFF` | BAR2 memory decode off. Unbind the PF from vfio, `setpci -s <bdf> COMMAND=0x02`, then poke (the reinit script does this). |
