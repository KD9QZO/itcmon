# mcr — Multi-Channel Receiver

One SDR, many ITC channels. mcr pulls raw I/Q from `rtl_tcp`, mixes each
enabled 220 MHz channel to baseband, decimates, filters, gates out RF bursts
and streams each burst over UDP to a per-channel `s2p` decoder that it spawns.

| | RPi (`rpi/v11/mcr`) | Windows (`mcr.exe`) |
|---|---|---|
| Format | ELF64 aarch64 PIE, stripped, 68 KB | PE32+ x86-64 console, stripped, 357 KB |
| Links | `libliquid.so.1`, `libc` (pthread, dlopen) | `cygwin1.dll`, `cyggcc_s-seh-1.dll`; liquid-dsp static |
| Compiler | GCC 14.2.0 (Debian) | Cygwin GCC |
| Entry | `main` @ 0x1a00 | `main` @ 0x100441b40 |

## Command line [C]

`getopt` string (both builds): `ae:hDHnd:g:c:p:q:`

| Flag | Effect | Global (RPi) |
|---|---|---|
| `-a` | Enable every channel in the table at both FR and HR; also makes the `mcr.json` channel list be skipped | `g_420acc` |
| `-e N` | ppm correction (sent to rtl_tcp cmd 0x05) | `g_420ac4` |
| `-d N` | RTL device index (passed to `rtl_tcp -d`) | `g_420248` |
| `-g F` | RF gain in dB, stored ×10 as an int (0 → AGC) | `g_420ac0` |
| `-c CH` | Single-channel mode: wipes the slot table and enables just CH | `g_420250` |
| `-p N` | UDP base port for s2p (default 17000; HR uses base+2000) | `g_42023c` |
| `-q F` | Burst squelch level (float, default 5.0) | `g_420230` |
| `-n` | Do **not** spawn s2p children (run them yourself) | `g_42024c = 0` |
| `-D` | Verbose console output | `g_420274` |
| `-h`, `-H` | Accepted by getopt but have no handler in either build (no usage text exists) | — |

`-n`, `-c` and `-p` are not in the user docs. **[C]**

## Configuration [C]

Search order for every file: `local/<name>` then `./<name>`.

### `channels.json`

Parsed with a small hand-written strstr/sscanf scanner (no JSON library):
`"channels"` array of `{"channel": N, "frequency": Hz}`. On failure it prints
`using built-in list` and uses a 26-entry table compiled into `.rodata`
(identical in both builds): channels 101, 102, 107, 108, 113, 114, 125–128,
131, 132, 134, 141, 142, 147, 148, 153, 154, 165–168, 171, 172, 174, each at
`217 587 500 + 25 000 × ch` Hz. Channel 176, which the shipped
`channels.json` lists, is not in the built-in table.

### `mcr.json`

Also hand-parsed. Keys actually looked up:

| Key | Both | Windows only |
|---|---|---|
| `"rtl_device"` (int, default 1 before parse; negative → probe librtlsdr and pick one) | ✓ | |
| `"ppm"` (int) | ✓ | |
| `"biast"` (`true` → rtl_tcp cmd 0x0E) | ✓ | |
| `"rfgain"` (float dB, default 10.0 dB before parse) | ✓ | |
| `"channels"` → `{"channel", "mod":"HR"/"FR", "enable": true/false}` | ✓ | |
| `"rtltcp_host"`, `"rtltcp_port"` | | ✓ |

`"squelch"` is **not** read by either build. **[C]**

## Threads and processes [C]

```
main
 ├─ load channels.json, mcr.json, parse argv
 ├─ (rtl_device < 0) dlopen librtlsdr / rtlsdr.dll / cygrtlsdr-0.dll,
 │     rtlsdr_get_device_count / _name, pick device, dlclose
 ├─ plan sample rate + tune frequency, design filters (liquid-dsp)
 ├─ fork/exec rtl_tcp           (unless Windows rtltcp_host/port set)
 ├─ fork/exec ./s2p per enabled channel × rate   (unless -n)
 ├─ 2 × DSP worker threads   (thread_entry, ids 0 and 1)
 ├─ 1 × acquisition thread   (TCP client to rtl_tcp)
 └─ supervisor loop: every 3 s, pthread_kill(acq,0) liveness + waitpid(WNOHANG) on each s2p
```

### rtl_tcp child

* RPi: `rtl_tcp -a 127.0.0.1 -p 1234 -d <dev>` via `execvp` (from `$PATH`).
* Windows: `./rtl_tcp.exe -a 127.0.0.1 -p <port> -d <dev>`; aborts with
  "'rtl_tcp.exe' was not found in this folder!" if missing. With
  `rtltcp_host`/`rtltcp_port` in `mcr.json` it prints
  "Using external rtl_tcp at %s:%d" and spawns nothing.
* stdout/stderr go to `/dev/null` unless `-D`.
* On connect failure or stream stall: SIGTERM then SIGKILL the daemon
  ("Daemon stubborn. Escalating to SIGKILL..."), respawn, sleep 60 s, retry.

### s2p children

For each channel slot with FR enabled: `./s2p -r <17000+ch> -m FR`;
with HR enabled: `./s2p -r <19000+ch> -m HR`. stdout/stderr → `/dev/null`.

* RPi: if a child dies it logs the PID, exit code or signal and clears the slot. No restart.
* Windows: logs `s2p (PID %d) for CH %d [%s] exited`, then restarts it
  (`Restarted s2p for CH %d [%s] pid %d (port %d)`), but not if the last restart
  for that slot was under an hour ago.

## rtl_tcp control sequence [C]

Sent once per connection, 5-byte commands (`u8 cmd, u32 BE arg`) with 10 ms gaps:

| Order | Cmd | Meaning | Value |
|---|---|---|---|
| 1 | 0x02 | sample rate | planned SDR rate |
| 2 | 0x01 | center frequency | planned tune Hz |
| 3 | 0x05 | freq correction | ppm |
| 4a | 0x03 | gain mode = 0 (auto) | if gain == 0 |
| 4b | 0x03, 0x04 | gain mode = 1 (manual), tuner gain (tenths of dB) | if gain ≠ 0 |
| 5 | 0x0E | bias-tee on | if `biast` |

The 12-byte rtl_tcp dongle-info header is not parsed; reads go straight into a
128 KiB buffer. **[C]** (header skipping not observed. **[I]** It is absorbed as
6 junk samples on the first block.)

## Sample-rate planning [C]

* Per-channel output rate is fixed at **192 000 S/s**. SDR rate =
  `192 000 × decim`.
* `decim` is chosen from the span of enabled channels, with a floor of
  960 kS/s (decim ≥ 5) and a cap of **2.56 MS/s**. Exceeding it is fatal:
  "required SDR sample rate %d Hz exceeds maximum %d Hz. Enable fewer/closer channels."
* The tune frequency is the span midpoint, nudged so no enabled channel sits
  within 25 kHz of DC (the `fabs(f - center) < 25000` check). **[C]** for the
  check; **[I]** for its DC-spur purpose.
* With nothing enabled: decim 5, 960 kS/s, tune 220.5 MHz.
* u8→float LUT: `(x − 127) / 128`.

## DSP chain per channel [C] (structure), [I] (exact tuning)

```
u8 I/Q ─► LUT ─► nco_crcf_mix_block_down(f_ch − f_tune) ─► firdecim_crcf(decim, Kaiser, len = 10·decim+1)
          ─► 192 kS/s complex
              ├─ FR: firfilt_crcf(RRC, k = 192000/decim_rate/16000, m = 4, len = 8k+1) ─► burst gate ─► UDP 17000+ch
              └─ HR: firfilt_crcf(RRC, k = …/8000,  m = 4, len = 8k+1)              ─► burst gate ─► UDP 19000+ch
```

* The two worker threads each take a full copy of every 128 KiB acquisition
  block and process a share of the 32 channel slots (slot = 1 024 240 bytes;
  FR and HR state live at +0 and +512 128 in a slot). **[C]** layout;
  **[I]** the split rule between threads.
* Burst gate: energy above a noise floor × squelch opens a burst; it closes on
  energy drop or a length cap ("force-close len %d (floor was too low?)"). `-D`
  prints `=== Ch %d %s: burst %6d, len %5d`. **[I]** exact detector math.

## UDP burst stream to s2p [C]

Each burst is cut into datagrams of ≤ 180 complex samples:

```
offset size  field
0      1     flags: bit0 = 1 on the final datagram of the burst
1      1     0
2      2     sequence number, big-endian, 0 for the first datagram of a burst
4      8·n   n ≤ 180 samples, each float32 I, float32 Q (host little-endian)
```

Maximum datagram 1444 bytes, destination 127.0.0.1. See
[protocols.md](protocols.md#mcr--s2p-udp) for how s2p reassembles it.

## Key functions (RPi addresses, angr base 0x400000)

| Addr | Role |
|---|---|
| 0x401a00 | `main` |
| 0x402580 | load `channels.json` |
| 0x405224 | load `mcr.json` |
| 0x405894 | librtlsdr probe / device pick |
| 0x404700 | sample-rate + tune planning, per-slot NCO/decimator/RRC/UDP setup |
| 0x404520 | filter design (`liquid_firdes_kaiser`, `liquid_firdes_rrcos`) |
| 0x403490 | DSP worker thread |
| 0x402ce0 | burst → UDP datagrams (`sendto`) |
| 0x4028e0 | fork/exec `./s2p` children |
| 0x405a04 | fork/exec `rtl_tcp` |
| 0x405b90 | rtl_tcp command sequence |
| 0x405d60 | acquisition thread (TCP recv, u8→float, hand-off to workers) |
| 0x4024b0 | SIGINT/SIGTERM handler: kill children, exit |

Windows equivalents: `main` 0x100441b40, s2p exec 0x1004012a0, s2p spawn loop
0x1004017c0, `mcr.json` loader 0x1004030b0, rtl_tcp spawn 0x1004038a0, UDP send 0x100401a70.
