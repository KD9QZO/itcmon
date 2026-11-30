# The rest of the Windows v1.1 set

Everything in `windows/itcmon-v11.zip` that is an executable, other than mcr
and s2p. The DLLs in the zip are stock runtime libraries: Cygwin (`cygwin1`,
`cyggcc_s-seh-1`, `cygstdc++-6`, `cygzmq-5`, `cygsodium-23`, `cygmdb-1`,
`cygglib-2.0-0`, `cygiconv-2`, `cygintl-8`, `cygpcre2-8-0`, `cygusb-1.0`) plus
`rtlsdr.dll`, `pthreadVC2.dll` and `msvcr100.dll` for the MSVC-built `rtl_tcp.exe`.

| Executable | What it is | Built with |
|---|---|---|
| `itcmon.exe` | GUI monitor/decoder, JSON publisher | Python 3.13 + Tkinter + pyzmq, PyInstaller one-file |
| `i2a.exe` | WIU/CTC → ATCSMON gateway | Cygwin GCC, = `src/i2a.c` |
| `igw.exe` | Aggregator/router for WIU, loco, beacon JSON | Cygwin GCC, = `src/igw.c` |
| `addmcp2wiu.exe` | Merge ATCSMON MCP data into a wius JSON | Cygwin GCC 13.4, cJSON static, symbols kept |
| `mdbconvert.exe` | CSV (from mdb-export) → `.mcp` INI-ish text | Cygwin GCC 13.4, symbols kept |
| `mdb-export.exe` | Stock mdbtools `mdb-export` | Cygwin, `cygmdb-1.dll` |
| `rtl_tcp.exe` | Stock osmocom `rtl_tcp` with `-T` bias-tee | MSVC, `rtlsdr.dll` + `pthreadVC2.dll` |
| `split-wius.exe` | Split a monolithic `wius.json` into `wius/RRR/RRRSSS.json` | Python 3.13, PyInstaller |

---

## itcmon.exe

PyInstaller bootloader (cookie `MEI\x0c\x0b\x0a\x0b\x0e`, `python313.dll`)
with one application module, `itcmon.py` (~3 200 lines), plus the Tk runtime
and pyzmq. Decoded from bytecode. **[C]** unless marked.

**CLI**: `itcmon [-d|--directory DIR]`. DIR is searched first for config/JSON files.

**Inputs**

* One ZMQ SUB thread per enabled server in `itcmon.json` (`tcp://ip:port`,
  `SUBSCRIBE ""`, `RCVTIMEO 1000`, `LINGER 0`, 2 s reconnect). These are the s2p PUB sockets.
* Files: `itcmon.json`, `decoders.json`, `emp.json`, `rrdata.json`,
  `itcmon.settings` (each `local/` first), `wius/RRR/RRRSSS.json` loaded on
  demand when the first WIU of that railroad+subdivision is heard. A legacy
  monolithic `wius.json` is detected and warned about, not loaded.
* `packets.hex` for Playback.

**Dispatch** (`process_packet`): drop unless `data[0]==0x49`. `type=data[3]`,
`payload=data[5:]`. Types > 0x7F are ignored.

| Type | Handler | Tab |
|---|---|---|
| 0x33, 0x34 | `decode_wiu_status` | WIU Status |
| 0x02 | `decode_base_beacon` | Beacons (click → opens Google Maps at lat/lon in the browser) |
| 0x01, 0x03 | `decode_radios` | Radios |
| 0x04 | `decode_radio_acq` | ACQ |
| 0x05 | `decode_cntl` | CNTL |
| 0x06 | `decode_time` | TIME |
| 0x07 | `decode_t07` | Others |
| other | `decode_special_cases` (0x70 loco/wayside names) + `decode_with_json` (decoders.json DSL, EMP 7120–7126 → CTC tab) | All Others / CTC / Locos |

**Outputs**

* ZMQ PUB `tcp://*:18001` (hard-coded): JSON `WIU`, `loco`, `beacon`, `CTC`
  messages (see [protocols.md](protocols.md#json-on-zmq-itcmon-18001-igw-zjpub)).
  WIU messages still carry the deprecated `inew` / `indicators` keys.
* "Save WIUs" writes guessed templates into `wius/RRR/RRRSSS.json`. The
  auto-template marks 2-bit chunks as switches and 5-bit chunks as signals.
  The wayside radio ID learned from 0x70 name messages is stored as `"rid"`.
* "Record" appends raw frames to `packets.hex` (types 0x02 and > 0x07 only).
  "Snapshot" writes the last 20 frames.

**Housekeeping**: hourly purge of WIU rows older than 36 h (2 h for unknown
railroads). "All Others" capped at 5 000 lines.

**Key functions**: `subscriber_thread`, `process_packet`, `decode_*` above,
`decode_with_json` / `_decode_json_field` / `_format_value` (the
decoders.json interpreter), `decode_emp`, `generate_wiu_ind_template`,
`ensure_wiu_subdivision_loaded`, `publish_*_update`, `extract_name`
(parses `l.<rr>.<unit>` / `w.<rr>.<name>`), `check_wayside_name` (maps a
wayside name to WIU IDs with prefix `7<rr#><name>`).

---

## i2a.exe (and RPi `i2a`)

Built from `src/i2a.c`. The string tables match both platform builds exactly,
apart from commented-out debug prints. **[C]**

* CLI: `-D` debug, `-r PORT` / `-h HOST` (upstream JSON PUB, default
  127.0.0.1:18001 or `i2a.json` `server`), `-c` CTC mode (forward only
  `proto=="CTC"`), `-a` force opposing non-stop signal pairs to stop, `-b` daemonize.
* In: ZMQ SUB to itcmon or igw JSON. `i2a.json`, `rrdata.json`,
  `wius/RRR/RRRSSS.json` (reloaded when mtime changes, checked every 120 s).
* Out: ATCS-family datagrams to ATCSMON (see [protocols.md](protocols.md#i2a--atcsmon-tcp-4801--udp)),
  `i2a.status`.
* Logic: hex `data` → indicators via the WIU `ind` template → `atcs.ibits`
  bit positions (`…GK` = signal clear, `NWK`/`RWK` = switch) → packet builder
  chosen by `atcs.proto` (`#`, `G`, `g`, `s`, `a`).

## igw.exe (and RPi `igw`)

Built from `src/igw.c`. String tables match both builds. **[C]**

* CLI: `-D` debug, `-b` daemonize (fork before ZMQ init).
* In: ZMQ SUB to every `servers[]` entry (s2p binary frames) and, optionally, a
  ZMQ ROUTER on `zjin.port` for authenticated JSON from other igw instances.
* Out: ZMQ PUB on `zjpub.port` (default 18001) and a DEALER to each `zjout.servers[]`.
* Decodes from s2p frames: 0x02 beacon, 0x01/0x03/0x04 (loco last-seen),
  0x33/0x34 WIU, 0x70 msg 0x21 (loco name). De-duplicates as described in
  protocols.md. Only `proto=="PTC"` JSON is accepted on zjin.
* Tables: 1 024 WIUs, 500 locos, 500 beacons, 16 credentials, 128 authorized clients, 32 upstream/downstream servers.

## addmcp2wiu.exe

Symbols kept: `main`, `load_mcp_file`, `trim`, `print_json_custom`, cJSON. **[C]**

* Usage: `addmcp2wiu <mcp_file.txt> <wius.json>`.
* `load_mcp_file` reads INI-style lines (skips blank lines and `;` comments) and
  collects, per `MCPAddressN` record: `MCPAddress` (`%*[^=]=%s`), `MCPName`,
  `MCPIndicationBits` (int), `MCPIndicationMnemonics`, `MCPProtocol`. A record is
  committed when the next `MCPAddress` line appears, and at EOF.
* Protocol letter from `MCPProtocol`: contains `Genisys`/`genisys` → `'s'`,
  `ATCS` → `'#'`, `Ares`/`ARES` → `'a'`, else `' '`.
  * **Quirk [C]:** Genisys maps to `s` (the SCS-128 builder in i2a), not `g`,
    although the docs list `g` for Genisys. ATCS is checked after Genisys, so
    a string containing both ends up `#`.
  * **Bug [C]:** the record flushed at EOF never gets the `' '` default, so
    an unmatched protocol there gives an empty `proto` string.
* For each `waysides` entry whose `"name"` equals an `MCPName` exactly
  (case-sensitive), it replaces `"atcs"` with `{mcp, proto, ibitsn, ibits}`
  and prints `MATCH: WIU … MCP: … Name: …`.
* It rewrites the same file as `{"waysides": {...}}` using its own pretty
  printer. **Top-level keys other than `waysides` (e.g. `version`,
  `description` written by split-wius) are dropped.** [C]
* Record capacity: entries are 1 180-byte structs in a static array. No
  bound check on the count was seen. [I] (a very large MCP file could overflow it)

## mdbconvert.exe

`main` only. **[C]**

* stdin: CSV with a header row (as `mdb-export file.mdb MCP` emits).
* stdout: for each data row *j* (1-based) and each column *k*:
  `<HeaderName_k><j>=<value>`, with surrounding quotes stripped and
  non-printing characters dropped. The last two columns of each row are
  skipped (loop runs `nfields − 2` times).
* It does **not** emit the `[MCPInformation]` / `Count=` lines from the doc's
  example. addmcp2wiu doesn't need them.
* Fixed 4 096-byte line buffer and 1 024-byte field-name slots, no bounds checks. [C]

## mdb-export.exe

Unmodified mdbtools `mdb-export` (usage text, options `-H -Q -d -R -I -D -S -q -X`,
links `cygmdb-1.dll`). Used only as `mdb-export region.mdb MCP | mdbconvert > region.mcp`.

## rtl_tcp.exe

Stock osmocom `rtl_tcp` ("an I/Q spectrum server for RTL2832 based DVB-T
receivers"), MSVC build, options `-a -p -f -g -s -b -n -d -P -T -D`. The `-T`
bias-tee and `-D` direct-sampling flags mark it as a recent upstream/rtl-sdr-blog
variant. mcr spawns it as `./rtl_tcp.exe -a 127.0.0.1 -p <port> -d <dev>`.

## split-wius.exe

PyInstaller bundle of `split-wius.py`. **[C]**

* Usage: `split-wius [path_to_wius.json]` (default `wius.json`).
* Groups `waysides` by `wiu_id[1:4]` (railroad) and `[4:7]` (subdivision).
  Skips IDs that are not 12 characters or don't start with `7`.
* Writes `wius/RRR/RRRSSS.json` with `version`, `description`, `waysides`.
  For each WIU it keeps only `name`, `sig`, `ind` (one compact item per line)
  and `atcs`. **`MP` and `rid` are dropped.** [C]
