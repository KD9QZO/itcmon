# s2p — Signal to Packets

One s2p process per channel × rate. It receives a burst of complex baseband
samples from mcr over UDP, finds the preamble, demodulates π/4-DQPSK, decodes
the 24-bit link header, de-interleaves and Reed-Solomon-corrects the body,
checks CRC-16, reassembles fragmented type-0x70 messages, and publishes each
good packet as a small binary frame on a ZMQ PUB socket.

| | RPi (`rpi/v11/s2p`) | Windows (`s2p.exe`) |
|---|---|---|
| Format | ELF64 aarch64 PIE, stripped, 68 KB | PE32+ x86-64, stripped, 27 KB |
| Links | `libzmq.so.5`, `libm`, `libc` | `cygwin1.dll`, `cygzmq-5.dll` |
| Entry | `main` @ 0x400e00 (angr base) | `main` near 0x100404e70 |

## Command line [C]

Hand-rolled argv scan (no getopt):

| Arg | Effect |
|---|---|
| `-r PORT` | UDP port to receive on (default 17000). ZMQ PUB binds `tcp://*:PORT+1000` |
| `-m FR` | Full rate: 12 samples/symbol at 192 000 S/s → 16 ksym/s, min burst 576 samples |
| `-m HR` | Half rate: 12 samples/symbol at 96 000 S/s → 8 ksym/s, min burst 576 samples |
| `-D` | Dump every good packet (`GOT: type %02x, len %3d : <hex>`) and periodic stats |

Built-in defaults when `-m` is absent (from `.data`, identical in both builds):
12 SPS, min length 1176, 192 000 S/s.

Startup banner: `s2p initializing Full Rate (16k)|Half Rate (8k) in STREAM-FRAMED mode (SPS: %d, min_len: %d, port: %d)`.

## Input: burst reassembly from UDP [C]

```
recvfrom(4096) → need ≥ 4 bytes
seq = BE16(bytes 2..3)
seq == 0      → start of a new burst (flush an unterminated old one with a warning)
seq != expected → "Sequence gap detected!", drop the whole burst
append (len−4)/8 complex samples (warn if not a multiple of 8)
flags bit0    → end of burst → run decoder on the accumulated samples
```

Burst buffer cap is 0x7D00 = 32 000 samples ("Arena memory capacity exhausted").
Bursts shorter than `min_len` are discarded.

## Demodulation [C] structure / [I] naming

1. **Preamble search**: slide over the burst. For each candidate start, take 6
   symbol-spaced phase differences (`atan2f`) and average
   `|Δφ + 3π/4|`. The lowest score under a threshold wins. So the preamble is a
   run of constant −135° per-symbol phase steps. [C] math; [I] "preamble".
2. **Symbol timing**: cubic (Catmull-Rom style) interpolation between samples
   at fractional offsets. [C]
3. **Symbol decisions**: differential phase quantised to ±π/4, ±3π/4.
   That is π/4-DQPSK, 2 bits/symbol, with soft reliabilities kept per bit. [C]
4. **Sync word**: the Windows build expands the ASCII constant
   `f337eeb637660672` into a 64-bit table (one bit per nibble bit) at startup
   (`0x100401c40`). That is the bit pattern it correlates against after the
   preamble. [C] for the table; [I] that it is the frame sync word. The RPi
   build has no such string. The equivalent logic is presumably inlined or
   stored as numeric constants. [I]
5. **Header**: a K=7, rate-1/2 convolutional code with generators
   **0o171 / 0o133** (0x79 / 0x5B, the "NASA standard" pair). Parity tables
   are built at startup (`sub_401a20` RPi, `sub_100401830` Win) and Viterbi
   metrics initialise to 1e6. [C] polys; [I] that only the header (not the body)
   is convolutionally coded.

## Link header (24 bits) [C]

```
bit 23 ........ 15 | 14 .. 11 | 10 ........ 3 | 2 .. 0
      length (9)   |  mod (4) |   type (8)    | check (3)
```

* The 3-bit check is the remainder of the 24-bit word under generator
  `x³ + x + 1` (0xB): bits 23..3 are long-divided by `0xB << (i−3)`. Non-zero
  remainder → `hdrerr`.
* Accept only if: `length ≤ 192` (RPi) / `2 ≤ length ≤ 192` (Win);
  `type ≠ 0`; `type >> 4 ∈ {0, 3, 5, 7}`; **`mod == 1`**.
* `length` is the body length in bytes, including CRC (and MAC for types > 5). [I]

## Body FEC [C]

* The body is carried in `nblk = (length + 12) / 12` Reed-Solomon codewords
  of **RS(16,12)** over GF(2⁸): Phil Karn `init_rs_char(symsize=8,
  gfpoly=0x11D, fcr=0, prim=1, nroots=4, pad=239)`. That is the "12,16 FEC"
  that `doc/2-itc-overview.txt` mentions.
* Bytes are **block-interleaved**: received byte *i* goes to codeword
  `i mod nblk`, row `i div nblk`, so the codewords are the columns of a 16 × nblk matrix.
* Decoding is tried with no erasures first. On failure it retries with the 2,
  then 4, least-reliable byte positions (from the per-byte soft minimum) as
  erasures. The stats counter "retries successful" counts these.
* After RS, data bytes are packed back (12 per codeword) and checked with
  **CRC-16, poly 0xA001 (reflected 0x8005), init 0, no xorout**
  (i.e. CRC-16/ARC). The check passes when the CRC run over data+CRC is 0.

## Output frames (ZMQ PUB) [C]

```
offset size field
0      1    'I' (0x49), protocol tag
1      2    payload length, big-endian
3      1    ITC packet type (the header's type field)
4      1    0x00
5      n    payload
```

* type ≤ 5: payload = body minus the 2 CRC bytes.
* type > 5 (except 0x70): payload = body minus the last 6 bytes (CRC + 4 bytes).
  **[I]** The 4 bytes are the truncated HMAC that the overview doc says can't be checked.
* type 0x70: goes through fragment reassembly (below), only if > 20 bytes.

Frames are sent with `zmq_send(…, 0)` on a PUB socket with no topic prefix.
Subscribers use an empty subscription.

## Type 0x70 fragment reassembly [C]

Fields read from the 0x70 body (offsets into the post-CRC payload):

| Off | Size | s2p name (debug print) | `decoders.json` name |
|---|---|---|---|
| 0 | 3 | tid | TID |
| 3 | 3 | rid | RID |
| 6 | 1 | serial | Flags1 |
| 7 | 1 | seg (index) | Ser# |
| 8 | 1 | low nibble = segs in this fragment, high nibble kept | Pri:4 / Type:4 |
| 11 | 2 | total data length (BE) | DLen (in the Type=1/0xE sub-layout) |

* Segment 0 allocates a slot sized `((DLen+11)/12 + 1) × 12 + 16` and copies bytes 9…
* Later segments with the same (tid, rid, serial) append. When the segment
  count reaches the total, s2p emits one frame `'I' len 0x70 …` with
  `len = DLen + 12`, capped at 3075 bytes ("zbuf not big enough").
* 100 concurrent slots. A slot expires after 15 s idle. "out of fragment slots!!" when full.
* An unfragmented 0x70 (seg 0, segs ≤ 1) is emitted directly. The Windows build
  first checks `DLen + 20 < len` and otherwise logs "t70 complete packet short".
  The RPi build has no check. [C]

The two builds name the fields differently (s2p's debug print versus
`decoders.json`). Which naming is right is unresolved. [I]

## Statistics (`-D`) [C]

Printed periodically: total bursts, bursts with sync start, max sync index,
too short, retries successful, preambles seen, L1 header error, data CRC error,
data FEC error, data decoded.

## Key functions (RPi, angr base 0x400000)

| Addr | Role |
|---|---|
| 0x400e00 | `main`: argv, `init_rs_char`, ZMQ PUB bind, UDP loop |
| 0x401920 | open/bind UDP socket |
| 0x401a20 | build K=7 conv-code parity tables |
| 0x401ac0 | header Viterbi decode |
| 0x401de4 | bits → bytes with per-byte min reliability |
| 0x401e70 | preamble search (phase-step metric) |
| 0x402044 | cubic interpolator |
| 0x402310 | CRC-16 (0xA001) |
| 0x402370 / 0x402440 | header parse (debug / strict) |
| 0x402530 | body: de-interleave, RS with erasure retries, CRC, emit |
| 0x402ba0 | demod one packet from a start index |
| 0x403240 | per-burst driver: loop preamble → demod |
| 0x4013c0 | type-0x70 fragment reassembly + emit |
| 0x4034a0 | `decode_rs_char` |
| 0x404200 | `init_rs_char` |
| 0x401844 | stats print |
