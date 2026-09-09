# Graph Plugin Testing Guide

End-to-end testing of the **graph aggregator plugin** — sim, build, bring-up, hardware
functional + high-rate tests. Assumes the base environment from the
[OpenNIC Shell Setup Guide](OpenNIC-Shell-Setup-Guide). **Record format: v3**
(`version 0x03`). See the repo `README.md` for the file/tooling overview.

## What the plugin does

Steps 1–2 of the Anonymized Network Sensing Graph Challenge on the **RX/ingress path** of
`box_250mhz`: extract each IPv4 packet's fields, drop the original, pack many records into
one host-bound `0x88B5` frame. TX path and `box_322mhz` stay pass-through.

```
network → CMAC RX → extract → aggregate → QDMA C2H → host (EtherType 0x88B5)
```

### v3 record — 32 B per IPv4 packet

| Bytes | Field | Size | Notes |
|-------|-------|------|-------|
| 0–7 | `REC_FIXED` | 8 | fixed `MsgHdr` tag `0x8100FD00_00000001` (big-endian) |
| 8–15 | `srcIP` | 8 | IPv4 right-aligned in a 64-bit field (high 4 bytes 0) for gmap |
| 16–23 | `dstIP` | 8 | IPv4 right-aligned in a 64-bit field |
| 24–25 | `protoCode`+`srcPort` | 2 | `protoCode(4b)` \| `srcPort(12b FloatingEncoder)` |
| 26–27 | `flagsCode`+`dstPort` | 2 | `flagsCode(4b)` \| `dstPort(12b FloatingEncoder)` |
| 28–31 | `pktLen` | 4 | IP total length right-aligned in a 32-bit field (BE) |

`protoCode` 4-bit one-hot: TCP=`1000`, UDP=`0100`, ICMP=`0010`, other=`0001` (always set).
`flagsCode` 4-bit `{ACK,RST,SYN,FIN}`; zero unless `IHL==5 & TCP`.
FloatingEncoder `value = mantissa(10b) << (exp(2b)*2)` — exact ≤1023, floored above; ports
zeroed unless `IHL==5 & TCP/UDP`. TTL is no longer carried. Non-IPv4 → no record.

### Output frame (`0x88B5`) — 32 B prefix + K × 32 B records

Slot 0 — link header (bytes 0–15):

| Bytes | Field | Size |
|-------|-------|------|
| 0–5 | Eth dst MAC | 6 |
| 6–11 | Eth src MAC | 6 |
| 12–13 | EtherType (`0x88B5`) | 2 |
| 14–15 | record count **K** (BE) | 2 |

Slot 1 — status descriptor (bytes 16–31):

| Bytes | Field | Size |
|-------|-------|------|
| 16–19 | `drop_count` (BE) | 4 |
| 20–23 | `frame_seq` (BE) | 4 |
| 24 | `flags` (bit0 partial, bit1 drops) | 1 |
| 25 | `version` (`0x03`) | 1 |
| 26–31 | reserved (zero) | 6 |

Records start at byte 32 (record *k* at `32 + 32k`). `K ≤ 45` (full = 1472 B); flushes at 45 records or idle timeout.

> **`graph_v5` adds a second egress mode.** With `MODE = 1` the same descriptor and
> records ship inside a routable **UDP/IPv4** frame: a 64 B prefix (Eth + IPv4 + UDP
> + descriptor + pad), records at byte 64, `K ≤ 44`. `MODE = 0` is byte-identical to
> the layout above. See [Configuration Registers](Configuration-Registers).

---

## Part 1: Simulation (cocotb)

Deps: `sudo apt install iverilog` + `pip3 install --user 'cocotb<2.0' cocotbext-axi scapy`.
```bash
cd ~/research/open-nic-graph-plugin/box_250mhz/tb && make    # make clean to reset
```
Runs on **Icarus** (no Vivado) via `sim_models.sv` — behavioral stand-ins for the
`axis_register_slice` IP + `xpm_cdc_single`. Golden model = `expected_record()`, mirroring
the RTL (FloatingEncoder + `REC_FIXED` tag + proto/flags codes) so records compare byte-exact.

**Expect `TESTS=10 PASS=10`:** TX pass-through + 200-pkt aggregation (byte-exact vs golden,
across idle/backpressure) + ARP/ICMP filtering + the throughput tests below.

### Throughput / drop-path
- **`run_test_overflow`** — 2000 min-size pkts at 1 rec/cycle, C2H sink starved (ready
  1-in-16) so the 512-deep FIFO overflows. Asserts conservation
  `delivered + drop_count == sent` (exact), `drop_count > 0`, drops-flag set, and delivered
  records are an in-order bit-exact subsequence (no corruption).
- **`run_test_sustained` ×4** — vs an *ideal* sink, isolates the datapath's own rate
  (records pop only in `ST_FILL`). Break-even = the single-beat (min-size) boundary:

| Case | Packet | Result |
|------|--------|--------|
| `min64_ifg` | 64 B + IFG (real 100GbE min-size) | **0 drops** |
| `min64_full` | 64 B gap-free (harder than the wire) | drops (intrinsic ceiling) |
| `pkt128` / `pkt256` | 128 B / 256 B gap-free | **0 drops**, byte-exact |

The datapath **sustains real 100GbE line rate drop-free**; any payload packet (≥2 beats)
drains with margin. Only a gap-free min-size flood (harder than the wire) outruns the
drain, and even then `drop_count` stays exact.

> Hardware line-rate testing is [Part 5](#part-5-dpdk-high-rate-load-test-100-gbe) (DPDK).
> Min-size at line rate is host-feed limited — push it via multiple H2C queues on the real
> path, not an in-FPGA generator (that bypasses the RX path under test).

---

## Part 2: Build the bitfile

Built in **open-nic-shell** (consumes the plugin via `-user_plugin`). One time, ~4–6 h:
```bash
setup-vivado && cd ~/research/open-nic-shell/script
rm -rf ~/research/open-nic-shell/build/au250_graph_v3
nohup vivado -mode batch -source build.tcl \
  -tclargs -board au250 -num_cmac_port 2 -num_phys_func 2 \
           -tag graph_v3 -impl 1 \
           -user_plugin /home/chettige/research/open-nic-graph-plugin \
  > ~/research/open-nic-logs/build_graph_v3.log 2>&1 &
```
Bitfile: `build/au250_graph_v3/.../impl_1/open_nic_shell.bit`.

> **Timing:** v3 **meets timing** — WNS +0.045 ns, WHS +0.010 ns (cleaner than v2,
> which held at −0.18 ns with all violations in stock QDMA). The aligned 256-bit fixed-slot
> packer adds no plugin critical path.

---

## Part 3: Program & bring up

```bash
setup-vivado && cd ~/research/open-nic-graph-plugin/test
./program_fpga.sh            # defaults to au250_graph_v3
sudo reboot                  # WARM reboot only — never PCIe rescan or hard reset
# after reboot:
~/research/open-nic-logs/load_driver.sh
sudo pip3 install scapy      # once (tests run as root)
```
Confirm `ens4f0`/`ens4f1` up with carrier.

> Caveats: WARM reboot only (hard reset erases the bitfile → reprogram). The old ICMP
> `loopback_test.sh` does **not** work — the plugin eats every IPv4 packet on RX.

---

## Part 4: Hardware functional tests

Both scripts ns-isolate `ens4f1` (else the kernel short-circuits the two interfaces),
capture `0x88B5` frames, and verify.
```bash
sudo ./run_graph_test.sh ens4f0 ens4f1 200     # bulk: 200 pkts, every 5-tuple in order
sudo ./run_fields_test.sh ens4f0 ens4f1        # v3 fields: proto/flags/len/ports field-by-field
sudo ./graph_dump.py -f /tmp/graph_agg.pcap -v # inspect frames (decodes ports/proto/len/flags)
```
**Pass:** all matched, `drop_count=0`, `version=3`, contiguous `frame_seq`; fields test
prints `PASS: all 11 field-test packets extracted correctly.`

---

## Part 5: DPDK high-rate load test (100 GbE)

scapy (Part 4) tops out far below line rate. Drive the plugin at **line rate** and replay
arbitrary pcaps (no rebuild) with **DPDK + the patched Xilinx QDMA PMD** (Han et al., arXiv
2409.07374). Both PFs DPDK-owned; QSFP ports back-to-back:
```
pktgen TX (PF0) → CMAC0 → QSFP0 ==loop== QSFP1 → CMAC1 → plugin → QDMA C2H → PF1 RX (pktgen)
```
**Full reproducible procedure → [DPDK Load-Generation Setup](DPDK-Load-Generation-Setup)**
(helper `test/onic_dpdk_reinit.sh`). The stock PMD does **not** work — needs the
`Xilinx/open-nic-dpdk` patches + `pcimem` register init.

### Results (v3)

- **Single queue:** min-size ~16.5 Mpps; ≥512 B saturates the 100 G CMAC (line rate).
  Aggregation **45:1**, `Errors 0/0`, `drop_count=0`.
- **Multi-queue (`NUMQ=8`, per-queue pcap):** real scan trace **~99 Mpps drop-free**
  (`Tx:Rx=45`); the generator plateaus ~100 Mpps by 4 queues = host/PCIe x16 ceiling (the
  plugin, ~163 Mpps in sim, is never the limit).
- **Full 57 GB real trace** streamed in one pass via `test/graph_replay` (`make -f
  Makefile.graph_replay`): **all 1,073,741,824 packets, `drop_count=0`**, tag OK, `frame_seq`
  contiguous. Fed from a **lz4-in-RAM** copy (`/dev/shm`) with **multi-queue TX (`NQ=4`) and
  per-worker TX mempools**, the whole trace runs at **15.20 Mpps / 70.7 s** (4.4× the raw-HDD
  baseline), every frame verified live. Paced by the **single reader core** (~18 Mpps turbo,
  ~13.4 Mpps sustained after a CPU power-limit step at ~34 s) — decode (~25 Mpps) and TX
  (~20 Mpps, `STUB=1` isolation) both have headroom above it. `NQ=8` is *slower* (contention);
  `NQ<3` is worker-bound (a maxed worker does ~7.8 Mpps). Going past ~18 Mpps needs multiple
  reader cores (shard into N independently-lz4'd files) — not yet done.
- The v2 bandwidth-vs-size sweep (91:1, with the arXiv:2409.07374 comparison) is on the
  [DPDK Load-Generation Setup](DPDK-Load-Generation-Setup) page as historical data.

### Replay a real trace
Raw-IP (`DLT_RAW`) traces need Ethernet encapsulation (`test/pcap_prep.py`), then
`-s 0:<slice.pcap>` (pktgen loops it). Capture returned frames (`enable 1 capture`), decode
with `graph_dump.py` / `graph_pcap_verify.py`. No-DPDK functional check:
`test/run_pcap_test.sh` (replays over onic, verifies vs the sent pcap).

---

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `only X/N matched … garbled records` | Setup-timing path biting (unlikely — violations are stock QDMA). Pipeline `fifo→frame_buf` + rebuild. |
| `WARN: drop_count=N` | Record FIFO overflowed (rate too high). Functional match may still pass. |
| `frame_seq gap` | A whole frame lost on the C2H/host path, not in the FPGA. |
| `no 0x88B5 frames found` | Plugin not emitting — check programming, carrier, driver, warm reboot. |
| `bad version` / wrong fields | Bitfile/host-script version mismatch — rebuild or update `test/`. |
| scapy kerberos/smb load errors | **Harmless** (crypto version); Ether/IP/TCP/UDP work. |
| System hangs after `insmod` | Not warm-rebooted first → unstable PCIe. Hard reset, reprogram, `sudo reboot`, load driver. |
| DPDK: first pktgen run loops, next shows no Port-1 RX | vfio reset wiped the steering regs. Re-run `test/onic_dpdk_reinit.sh` before **every** launch. |
| DPDK: TX climbs but Port-1 RX = 0 | Steering not programmed / stock unpatched PMD. Apply `open-nic-dpdk` patches + `pcimem` init. |
| `pcimem` readback `0xFFFFFFFF` | BAR2 decode off. Unbind PF from vfio, `setpci -s <bdf> COMMAND=0x02`, then poke (reinit does this). |
