# Wire and file formats between the itcmon programs

Byte offsets are 0-based. "BE" = big-endian. [C] = confirmed from code,
[I] = inferred.

## rtl_tcp → mcr (TCP 1234)

Standard osmocom rtl_tcp stream: interleaved unsigned 8-bit I, Q. mcr converts
with `(x − 127)/128`. Control is 5-byte `u8 cmd | u32 BE value`. mcr uses
cmds 0x01 freq, 0x02 rate, 0x03 gain mode, 0x04 gain (0.1 dB), 0x05 ppm,
0x0E bias-tee. See [mcr.md](mcr.md#rtl_tcp-control-sequence-c). [C]

## mcr → s2p (UDP)

Destination `127.0.0.1:(base + ch)`, base 17000 for FR and 19000 for HR. `mcr -p` changes the base. [C]

```
0   u8     flags      bit0 = last datagram of this burst
1   u8     0
2   u16 BE seq        0 = first datagram of a burst, +1 each datagram
4   n × {f32 I, f32 Q}  little-endian floats, n ≤ 180
```

Sample rate is 192 kS/s for FR [C]. s2p assumes 96 kS/s for HR [C on the s2p side; mcr's HR resampling step not traced, so I].

## s2p → consumers (ZMQ PUB `tcp://*:<udp+1000>`)

```
0   'I'            0x49
1   u16 BE len     payload length
3   u8  type       ITC link packet type
4   u8  0x00
5   payload[len]   CRC (and MAC on types > 5) stripped; 0x70 reassembled
```

Consumers in this release: `itcmon.exe` (`process_packet`), `igw` (`process_packet`). Both check `data[0]=='I'`, read `type=data[3]` and the payload from `data[5:]`. [C]

## ITC packet payloads (as decoded by itcmon.exe / igw)

All multi-byte integers BE. "Radio ID" = 24-bit. [C] field positions; field
names come from the authors' code. Their semantics are [I] unless stated.

### 0x01 QSTAT / 0x03 ACK (9 bytes)

| Off | Size | Field |
|---|---|---|
| 0 | 3 | TX radio ID |
| 3 | 3 | RX radio ID |
| 6 | 3 | flags |

Used to refresh "last seen" for known locomotives (either ID may be the loco).

### 0x02 Base beacon (≥ 21 bytes; itcmon wants ≥ 21 and uses 22)

| Off | Size | Field |
|---|---|---|
| 0 | 1 | flags |
| 1 | 3 | base radio ID |
| 4 | 4 | latitude, signed, ÷ 600 000 → degrees |
| 8 | 4 | longitude, signed, ÷ 600 000 → degrees |
| 12 | 1 | channel |
| 13 | 1 | rate |
| 14 | 1 | utilisation |
| 15 | 1 | flags2 |
| 16 | 6 | ch1…ch6, the local channel list |

itcmon rejects lat ∉ [21, 70], lon ∉ [−170, −50], or any channel ∉ [80, 220].

### 0x04 ACQ (9 bytes)

| Off | Size | Field |
|---|---|---|
| 0 | 1 | UTI (itcmon drops if `UTI & 0xF8`) |
| 1 | 3 | TX radio ID |
| 4 | 3 | RX radio ID |
| 7 | 1 | AVC |
| 8 | 1 | flags |

### 0x05 CNTL (slot allocation)

`0:3` TID, `3` seq, `4:12` 8 opaque bytes, then 4-byte groups
`addr(3) : value(1)` (itcmon displays them this way). [C] display; [I] meaning.

### 0x06 TIME

`0:3` TID, `3:9` = YY MM DD hh mm ss (binary, UTC per the overview doc).

### 0x07

Displayed raw only.

### 0x33 / 0x34 WIU status

| Off | Size | Field |
|---|---|---|
| 0 | 5 | WIU ID, 40-bit integer, valid range 700000000000–799999999999 (12 decimal digits, leading '7') |
| 5 | 1 | bit7 = TTL flag, bits6..0 = "vital" |
| 6 | 1 | low nibble = time |
| 7 | 1 | sequence |
| 8 | … | indication bit field (switches 2 bits, signals 5 bits, per WIU template) |

0x33 = periodic, 0x34 = response to a status request (doc). WIU ID digits:
`7 RRR SSS NNNNN`, where RRR is the railroad (`rrdata.json`), SSS the subdivision
(→ `wius/RRR/RRRSSS.json`), and the rest the unit. [C] for the split used by itcmon/split-wius/igw.

### 0x70 unicast (after s2p reassembly)

| Off | Size | Field |
|---|---|---|
| 0 | 3 | TID |
| 3 | 3 | RID |
| 6 | 1 | Flags1 / serial |
| 7 | 1 | Ser# / segment |
| 8 | 1 | Pri:4 / Type:4 |

itcmon / igw special case (msg byte 8 == 0x21): bytes 17..19 = radio ID, byte
21 = name length, then an ASCII name like `l.up.up+1234` (loco: type `l`, road,
unit) or `w.<rr>.<name>` (wayside). This is how locomotive IDs and wayside radio
IDs get learned. [C]

EMP-over-ITC (decoders.json `Type 0xE` branch): two C-strings (dst, src),
then `EVer:8 EMsg#:16 MVer:8 MFlags:8 Len:24 MSeq#:32 Mtime:32 QOS:16 Data`.
EMP message numbers 7120–7126 are treated as ATCS/CTC codeline: 7120 =
Status (indications), the rest = Control. itcmon publishes them as
`{"proto":"CTC","type":"S"|"C",…}`. [C]

## JSON on ZMQ (itcmon :18001, igw zjpub)

Compact (`separators=(',',':')`) single-frame JSON. Always check `proto`/`type`. [C]

```json
{"proto":"PTC","type":"WIU","WIUID":"780207750910","TTL":0,"seq":124,"data":"BDEF00",
 "inew":[...], "indicators":[...]}          // inew/indicators: itcmon only, deprecated
{"proto":"PTC","type":"loco","ID":"A1B2C3","name":"UP 1234","BID":"0F0E0D"}
{"proto":"PTC","type":"beacon","TID":"123ABC","lat":"41.123456","lon":"-87.654321",
 "chn":161,"ch1":101,"ch2":113,"ch3":0,"ch4":0,"ch5":0,"ch6":0}
{"proto":"CTC","type":"S","WIUID":"780212345678","data":"<codeline hex>"}
```

`BID` = the radio ID the loco was talking to (base). igw de-duplicates:
WIU on (ttl, seq, data) change; beacons at most once per 60 s per TID (table
expiry 1 h); locos at most once per 60 s. igw does not forward CTC. [C]

## igw zjout → zjin (ZMQ DEALER → ROUTER)

Auth is the last frame of a message: `{"auth":{"version":1,"secret":"<key>"}}`.
Replies: `{"auth_reply":{"version":1,"status":"ok"|"need_auth"|"reject","reason":…}}`
with reasons `bad_secret | unsupported_version | malformed | list_full`. Legacy
plain-string secret / `"ok"` / `"need_auth"` still accepted. Data = the JSON
objects above. The ROUTER authorizes by 16-byte random DEALER identity.
Re-auth every 180 s. Reconnect if no auth reply in 45 s or peer silent 360 s.
Plain text, no TLS or CURVE. [C] (`src/igw.c`)

## i2a → ATCSMON (TCP 4801 + UDP)

1. ATCSMON connects TCP to 4801. i2a binds an ephemeral UDP port, writes
   `"<port>\n"`, closes TCP.
2. i2a sends ATCS-format datagrams from that UDP socket to the client's
   address/port. Builders: ATCS `#`, ATCS-Genisys `G`, Genisys `g`, SCS-128 `s`, ARES `a`.
3. Keepalive: the 10 bytes `*KEEPALIVE` after 120 s of no traffic. Client
   dropped after 300 s without any inbound UDP.
Status file `i2a.status` rewritten hourly. [C] (`src/i2a.c`)

## Files

| File | Read by | Written by | Notes |
|---|---|---|---|
| `mcr.json` | mcr | user | hand-parsed. `squelch` ignored |
| `channels.json` | mcr | user | `{"channels":[{channel,frequency}]}` |
| `itcmon.json` | itcmon | itcmon | `servers[{name,ip,port,channel,enabled}]` |
| `itcmon.settings` | itcmon | itcmon | UI column widths |
| `decoders.json` | itcmon | user | rule DSL: `field "Name:bits:fmt"`, `select`+`match`, `out`; fmt `d`, `0Nx`, `t`, `*:s`, `0:s`, `N:s`, `*:x` |
| `emp.json` | itcmon | user | `{"messages":[{id,desc}]}` |
| `rrdata.json` | itcmon, i2a | user | `mappings[{rr,abbrev}]`, `signal_tables{RR:{code:aspect}}` |
| `wius/RRR/RRRSSS.json` | itcmon, i2a | itcmon ("Save WIUs"), split-wius, addmcp2wiu | `waysides{WIUID:{name,MP,sig,rid,ind[],atcs{mcp,proto,ibitsn,ibits}}}` |
| `packets.hex` | itcmon (playback) | itcmon (record/snapshot) | one raw s2p frame per line, uppercase hex incl. the `49…` header. Record keeps type 0x02 and > 0x07 |
| `igw.json` | igw | user | `servers[] zjpub{} zjin{port,credentials[]} zjout{servers[]}` |
| `i2a.json` | i2a | user | `server{host,port} port stops[]` |
| `i2a.status` | — | i2a | hourly counters |
