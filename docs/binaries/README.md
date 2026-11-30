# itcmon v1.1 binary map

Static reverse-engineering notes for the prebuilt itcmon v1.1 programs:

* `rpi/v11/` — aarch64 Linux (Raspberry Pi) builds of `mcr`, `s2p`, `i2a`, `igw`
* `windows/itcmon-v11.zip` — x86-64 Windows (Cygwin / PyInstaller / MSVC) builds of
  `mcr`, `s2p`, `i2a`, `igw`, `itcmon`, `addmcp2wiu`, `mdbconvert`, `mdb-export`,
  `rtl_tcp`, `split-wius`

Nothing was executed. Everything here comes from headers, imports, strings,
disassembly and decompilation (see [Method](#method)).

| Page | Covers |
|---|---|
| [mcr.md](mcr.md) | Multi-Channel Receiver: SDR front end, channelizer, burst gate, UDP fan-out (both platforms) |
| [s2p.md](s2p.md) | Signal-to-Packets: π/4-DQPSK demod, header code, RS(16,12) + CRC, ZMQ output (both platforms) |
| [protocols.md](protocols.md) | Every wire/file format between the programs, byte by byte |
| [windows-tools.md](windows-tools.md) | `itcmon.exe`, `i2a`, `igw`, `addmcp2wiu`, `mdbconvert`, `mdb-export`, `rtl_tcp`, `split-wius` |

## Confidence markers

Each claim is tagged:

* **[C] Confirmed**: read directly from code, strings, constants or the
  shipped source (`src/igw.c`, `src/i2a.c`).
* **[I] Inferred**: a reading of the code's intent, a field's meaning, or
  domain knowledge. Treat it as a hypothesis to check against captures.

## The pipeline at a glance

```
 RTL-SDR dongle
      │ USB
      ▼
 rtl_tcp  ──TCP 127.0.0.1:1234 (rtl_tcp protocol, u8 I/Q)──►  mcr
 (spawned by mcr, or remote on Windows via rtltcp_host/port)    │
                                                                 │ UDP 127.0.0.1, one socket per channel+rate
                                                                 │   FR: 17000+ch   HR: 19000+ch
                                                                 ▼   (float32 complex @ 192 kS/s FR / 96 kS/s HR)
                                                     s2p -r <udpport> -m FR|HR   (one process per channel+rate)
                                                                 │
                                                                 │ ZMQ PUB tcp://*:<udpport+1000>
                                                                 │   FR: 18000+ch   HR: 20000+ch
                                                                 │   binary frames: 'I' len16 type 0 payload
                     ┌───────────────────────────────────────────┼─────────────────────────────┐
                     ▼                                           ▼                             ▼
             itcmon.exe (GUI, ZMQ SUB)                    igw (ZMQ SUB)                 any ZMQ SUB client
                     │ ZMQ PUB tcp://*:18001 (JSON)              │ ZMQ PUB zjpub (default 18001, sample cfg 18002)
                     │                                           │ ZMQ ROUTER zjin  ◄── DEALER zjout of other igw
                     ▼                                           ▼
                    i2a (ZMQ SUB, default 127.0.0.1:18001) ── TCP 4801 handshake + UDP ──► ATCSMON
```

All arrows above are **[C]** except the HR sample rate on the UDP leg, which
is **[I]** (s2p assumes 96 kS/s for HR; how mcr halves its 192 kS/s channel
rate for HR was not traced end to end).

## Port map

| Port | Proto | Owner | Direction | Status |
|---|---|---|---|---|
| 1234 | TCP | `rtl_tcp` | mcr connects | [C] fixed on RPi; `rtltcp_port` on Windows |
| 17000+ch | UDP | `s2p -m FR` | mcr → s2p | [C] base overridable with `mcr -p` |
| 19000+ch | UDP | `s2p -m HR` | mcr → s2p | [C] (= base + 2000) |
| 18000+ch | TCP/ZMQ PUB | `s2p` FR | s2p → itcmon/igw | [C] (= UDP port + 1000) |
| 20000+ch | TCP/ZMQ PUB | `s2p` HR | s2p → itcmon/igw | [C] |
| 18001 | TCP/ZMQ PUB | `itcmon.exe` | JSON WIU/loco/beacon/CTC out | [C] hard-coded |
| 18001 default / `zjpub.port` | TCP/ZMQ PUB | `igw` | JSON out | [C] default collides with itcmon on one host |
| `zjin.port` (sample 18003) | TCP/ZMQ ROUTER | `igw` | upstream ingest | [C] |
| 4801 | TCP + per-client UDP | `i2a` | ATCSMON clients | [C] |
| 4014 | HTTP | `itcdir` (node, not a binary here) | directory | [C] from `src/` |

## Platform differences (headline)

| Area | Windows v1.1 | RPi v1.1 | Status |
|---|---|---|---|
| Remote rtl_tcp (`rtltcp_host` / `rtltcp_port`) | supported | **absent**: always 127.0.0.1:1234, always spawns local `rtl_tcp` | [C] strings + decompile |
| s2p crash handling | restarts a dead s2p, at most once per hour per channel/rate | logs "terminated unexpectedly", never restarts | [C] |
| rtl_tcp binary | `./rtl_tcp.exe` must be in cwd (bundled, MSVC build) | `rtl_tcp` from `$PATH` (distro `rtl-sdr` package) | [C] |
| librtlsdr probe | `rtlsdr.dll` then `cygrtlsdr-0.dll` | `librtlsdr.so` | [C] |
| DSP library | liquid-dsp statically linked | links `libliquid.so.1` | [C] |
| s2p header length check | 2..192 | 0..192 (type≠0 still required) | [C] |
| s2p unfragmented 0x70 sanity check | drops if `DLen+20 >= len` ("t70 complete packet short") | not present | [C] |
| s2p preamble pattern | ASCII hex constant `f337eeb637660672` expanded to 64 bits | equivalent pattern not located as a string | [C]/[I] |
| Toolchain | Cygwin GCC 13.4 (s2p/mcr), Python 3.13 + PyInstaller (itcmon, split-wius) | Debian GCC 14.2 (trixie) | [C] |
| Config search | `local/<file>` then `./<file>` | same | [C] |

## Things the docs say that the binaries don't do

* `mcr.json` key `"squelch"` (present in the Windows sample config) is **never
  read** by either mcr build: the string does not exist in either binary.
  Squelch is only settable with `-q`. **[C]**
* The RPi `mcr` ignores `rtltcp_host` / `rtltcp_port` (keys absent). The v1.1
  release notes describe this feature, but it is Windows-only. **[C]**
* `addmcp2wiu` maps an MCP `MCPProtocol` containing "Genisys" to `"s"`, not
  `"g"`, and the last MCP entry in a file never gets the default `' '`
  protocol. See [windows-tools.md](windows-tools.md#addmcp2wiuexe). **[C]**
* `igw` and `itcmon` both default to publishing on 18001, so they cannot run
  on the same host unless `igw.json` sets `zjpub.port` (the sample uses 18002). **[C]**

## Method

* Unpacked `windows/itcmon-v11.zip` into an isolated scratch directory. None of the
  binaries were run.
* `file`, `readelf`, `objdump -p`, `strings` per section, `nm` where symbols survive
  (`i2a.exe`, `addmcp2wiu.exe`, `mdbconvert.exe`, RPi `i2a`).
* radare2 5.5 for cross-references and x86-64 disassembly.
* angr 10 decompiler for the RPi `mcr`/`s2p` (aarch64) and the Windows `s2p`,
  `addmcp2wiu`, `mdbconvert`.
* `itcmon.exe` and `split-wius.exe` are PyInstaller one-file bundles (Python 3.13).
  The archives were unpacked with `pyinstxtractor-ng` and the `.pyc` code objects
  disassembled with CPython 3.13's `dis`, without importing or running them.
* `igw` and `i2a` binaries were diffed by string table against `src/igw.c` and
  `src/i2a.c`. Every active format string in the source is in both platform
  builds, and the binaries contain no extra format strings, so the shipped
  source is the source of both builds (only commented-out debug prints differ). **[C]**

SHA-256 prefixes of what was analysed:

| File | sha256[:16] | File | sha256[:16] |
|---|---|---|---|
| rpi `mcr` | 356632c2080465e7 | win `mcr.exe` | b6402ea93a9db867 |
| rpi `s2p` | 4aa42042ba5fcaaa | win `s2p.exe` | a68f4ebb2c9f6478 |
| rpi `i2a` | 6a4232d483e42a24 | win `i2a.exe` | d6e8e464e7a284d3 |
| rpi `igw` | 696c4351c19fcccb | win `igw.exe` | cf280a9f8a409689 |
| win `itcmon.exe` | 277c07a593e35561 | win `addmcp2wiu.exe` | a1f9cfbfab32deb3 |
| win `mdbconvert.exe` | 6e207a91cb75381c | win `mdb-export.exe` | 7ec2936caf38c3ae |
| win `rtl_tcp.exe` | 5da8a7a5c0b3a7d0 | win `split-wius.exe` | 098417f28cf8320d |
