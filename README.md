# DaVinci Resolve Micro Color Panel — Unofficial USB/HID Protocol Reference

> **UNOFFICIAL DOCUMENTATION — FOR EDUCATIONAL AND RESEARCH USE ONLY**
>
> This document is an independent, community reverse-engineered description of the USB
> HID protocol used by the **DaVinci Resolve Micro Color Panel**. It is **not**
> official documentation, is **not** affiliated with, endorsed by, or sponsored by
> Blackmagic Design, and comes with **no warranty of any kind**. Reverse-engineered
> protocols may be incomplete, wrong, or change between firmware revisions. Applying
> anything described here is done **at your own risk**; the authors are not responsible
> for damage to hardware, software, data, or warranty loss. Use this information only
> for learning, interoperability research, and personal experimentation, and do not
> present it as vendor documentation. All product names, trademarks, and registered
> trademarks are the property of their respective owners.
>
> **Status:** community draft, based on USB capture analysis and live hardware tests.
> Every claim below is tagged `[VERIFIED]`, `[INFERRED]`, or `[UNKNOWN]`.

---

## 0. Agent quick reference (read this first)

This section is intentionally dense and machine-oriented. Details, tables, and test
vectors follow in later sections.

```yaml
device:
  vendor: "Blackmagic Design"
  product: "DaVinci Resolve Micro Color Panel"
  usb_vid: 0x1edb
  usb_pid: 0xda0f
  configuration: 1
  hid_interface: 2
  interrupt_in_endpoint: 0x81
  read_buffer_bytes: 64
  transport_macos: "IOKit HID via hidapi; libusb/gousb claim_interface fails with LIBUSB_ERROR_ACCESS"
  transport_hidapi_read: "returns report ID as byte 0"
  transport_hidapi_feature: "SendFeatureReport takes full buffer including report ID"

input_reports:
  "0x02":
    length: 9
    meaning: "button bitmap, active-high"
    payload: "bytes 1..8 = 64 bits"
    button_id: "byte_offset*8 + bit_index; byte_offset is 1-based in the report"
    valid_ids: "8..59"
    state: "momentary; keep full bitmap, emit press/release edges"
  "0x05":
    length: 37
    meaning: "trackball and wheel relative deltas"
    values: "9 x signed 24-bit little-endian at offset 2 + 4*i (i=0..8)"
    pad: "byte 5+4*i is padding for i<8 (last value ends at byte 36)"
    scale: "divide raw int24 by 16.0 to get units"
    axes: "i=0..2 LEFT X,Y,WHEEL; i=3..5 CENTER X,Y,WHEEL; i=6..8 RIGHT X,Y,WHEEL"
    state: "relative delta per report; accumulate"
  "0x06":
    length: 65
    meaning: "12 rotary encoder relative deltas"
    values: "12 x signed 32-bit little-endian at offset 1 + 4*i (i=0..11)"
    padding: "bytes 49..64 are zero"
    scale: "divide raw by 360 -> ticks; accumulate per report (DO NOT DIFF PREVIOUS VALUE)"
    warning: "values are per-report deltas, NOT absolute counters"
    encoders: ["Y_LIFT","Y_GAMMA","Y_GAIN","CONTRAST","PIVOT","MID_DETAIL","COLOR_BOOST","SHADOWS","HIGHLIGHTS","SATURATION","HUE","LUM_MIX"]
  unknown_ids:
    action: "ignore safely; never crash; optionally log raw hex"

outputs:
  illumination:
    kind: "feature report"
    report_id: 0x03
    total_bytes: 3
    data: "[0x03, brightness, brightness]"
    brightness_range: "0..100 (do NOT use >100; values above ~100 wrap around)"
    off: "[0x03, 0x00, 0x00]"
    prerequisite: "send feature report [0x0a, 0x01] before illumination changes"
    refresh: "every 20-30 s while on"
  secondary_control:
    kind: "feature report"
    report_id: 0x0a
    total_bytes: 2
    data: "[0x0a, 0x01]"
  colour_leds:
    kind: "output report"
    report_id: 0x04
    total_bytes: 7
    payload: "6 bytes = 48-bit bitmap; bit n = payload[n/8] & (1 << (n%8))"
    behaviour: "bitmap of individual red/green indicator LEDs; bits independent/additive"
    all_mapped_on: "04 ff 05 00 00 00 00"
    all_off: "04 00 00 00 00 00 00"
  other_outputs:
    report_0x02: "output copy of 64-bit button mask; effect UNKNOWN"
    report_0x04_unmapped_bits: "bits 9 and 11..47 had no visible effect"
    feature_0x01_0x07_0x08_0x09: "present in descriptor, purpose UNKNOWN"

common_gotchas:
  - "Report 0x06 is DELTAS; differencing consecutive values causes random jumps."
  - "Brightness above 100 loops around instead of getting brighter."
  - "On macOS use hidapi/IOKit HID; libusb cannot claim HID interface 2."
  - "Trackball and encoder values are relative; accumulate into application state."
  - "Report 0x05 raw values have 4 fractional bits (divide by 16)."
  - "Only button IDs 8..59 are assigned; ignore bits 60..63 / 64..71."
  - "Unknown or short reports must be ignored without panicking."
```

---

## 1. Scope and provenance

**Scope.** This document describes the wire protocol of the USB HID interface of the
DaVinci Resolve Micro Color Panel: input reports, feature/output reports, decoding
rules, and verified control maps. It does **not** describe DaVinci Resolve software,
Blackmagic drivers, firmware flashing, or any official SDK/API.

**Provenance.** The information was independently reconstructed from:

- a USB packet capture of the panel enumerated as a HID device with endpoints for
  input reports `0x02`, `0x05`, `0x06` and output/feature reports;
- the device's IOKit HID report descriptor;
- structured live tests (rotating individual encoders clockwise/counter-clockwise,
  moving each trackball axis, pressing buttons, sending illumination and output
  reports);
- a camera-based bit sweep of output report `0x04` to identify which button LED lights
  for each bit.

An earlier community investigation of the same device exists at
<https://github.com/ra100/micro-color-panel-controller>. Some upstream findings were
incomplete or wrong (notably the encoder counter semantics and the number of working
trackball axes). This document records the corrected behaviour; upstream source code is
not copied here.

**Verification labels used in this document:**

| Tag | Meaning |
|-----|---------|
| `[VERIFIED]` | Directly observed on real hardware (USB traffic and/or camera/visual test). |
| `[INFERRED]` | Derived from the HID report descriptor or capture structure, not fully tested. |
| `[UNKNOWN]` | Observed report exists or is described by the descriptor, but its meaning is unknown. |

---

## 2. USB / HID transport

`[VERIFIED]`

| Property | Value |
|----------|-------|
| Vendor ID | `0x1edb` (Blackmagic Design) |
| Product ID | `0xda0f` |
| Configuration | 1 |
| HID interface | **2** |
| Interrupt IN endpoint | `0x81` |
| Typical read buffer | 64 bytes |
| HID report ID byte | First byte of every input/feature/output report |

The device is a composite USB HID device. The relevant HID interface is interface 2;
the panel's input reports arrive on interrupt IN endpoint `0x81`. Read with a short
timeout (for example 100 ms). Timeouts are normal when the user is not touching the
panel and are not errors.

### 2.1 macOS transport note `[VERIFIED]`

On macOS, interface 2 is claimed by the system IOKit HID driver
(`AppleUserUSBHostHIDDevice`). Attempting `libusb_claim_interface(..., 2)` (including
via `gousb`) fails with `LIBUSB_ERROR_ACCESS` (`libusb: bad access [code -3]`).
Use **IOKit HID / hidapi** instead, for example the Go binding
`github.com/sstallion/go-hid` or C `hidapi`:

- Enumerate VID `0x1edb`, PID `0xda0f` and open the HID interface for interface 2
  (or usage page `0xff00`, usage `0`).
- `read` returns the report **including** its report ID byte as byte 0 (so the buffer
  begins with `02`, `05`, `06`, ...).
- `sendFeatureReport` / `SendFeatureReport` takes the **full report including report
  ID** (`[0x03, b, b]`, `[0x0a, 0x01]`).
- `write` / `Write` sends an output report including report ID (for output report
  `0x04` and possibly `0x02`).

### 2.2 Linux transport note `[INFERRED]`

With libusb on Linux, detach the kernel driver from interface 2 (if attached), claim
interface 2, read interrupt endpoint `0x81` with 64-byte buffers, and send feature
reports via HID `SET_REPORT` control transfer:

```text
bmRequestType = 0x21
bRequest      = 0x09  (SET_REPORT)
wValue        = 0x0300 | report_id   (Report Type 3 = Feature)
wIndex        = 0x0002               (interface 2)
data          = full report including report ID
```

Output report `0x04` is sent as a normal output report (interrupt OUT endpoint if
present, or HID `SET_REPORT` output depending on transport) with data
`04 <6 payload bytes>`.

### 2.3 HID report descriptor summary `[VERIFIED]`

The IOKit HID descriptor exposes the following reports (data sizes exclude the report
ID byte). Reports marked "used" are covered in detail below.

| Report ID | Direction / type | Data bytes | Total incl. ID | Status |
|---:|---|---:|---:|---|
| `0x01` | Feature | 7 | 8 | `[UNKNOWN]` (looks like string/device info area) |
| `0x02` | Input | 8 | 9 | `[VERIFIED]` button bitmap |
| `0x02` | Output | 8 | 9 | `[UNKNOWN]` output copy of 64-bit mask |
| `0x03` | Feature | 2 | 3 | `[VERIFIED]` illumination brightness |
| `0x04` | Output | 6 | 7 | `[VERIFIED]` colour LED bitmap |
| `0x05` | Input | 36 | 37 | `[VERIFIED]` trackballs/wheels |
| `0x06` | Input | 64 | 65 | `[VERIFIED]` 12 encoder deltas + padding |
| `0x07` | Feature | 5 | 6 | `[UNKNOWN]` |
| `0x08` | Feature + Input | 1 + 1/2 | 2/3 | `[UNKNOWN]` (short report `08 00 64` seen at startup) |
| `0x09` | Feature | 32 | 33 | `[UNKNOWN]` |
| `0x0a` | Feature | 1 | 2 | `[VERIFIED]` secondary control (`0a 01`) |

All multi-byte values are **little-endian**. All report lengths below **include** the
report ID byte.

---

## 3. Input reports

### 3.1 Report `0x02` — buttons (9 bytes) `[VERIFIED]`

```text
byte:    0     1     2     3     4     5     6     7     8
value:  0x02   b1    b2    b3    b4    b5    b6    b7    b8
```

- `b1..b8` form a 64-bit active-high bitmap: bit set = button pressed.
- Button ID formula: `id = byte_offset * 8 + bit_index`, where `byte_offset` is the
  1-based byte index in the report (`b1` = offset 1) and `bit_index` is 0..7 (LSB first).
  - `b1` bit 0 → id 8; `b1` bit 7 → id 15; `b2` bit 0 → id 16; ... `b7` bit 3 → id 59.
  - Only IDs **8..59** are assigned. Bits producing IDs 60..63 and 64..71 are unused;
    ignore them.
- Reports are state snapshots / momentary events: a press sets the bit, a release sends
  the bitmap with that bit cleared (often all zeros). Keep the previous bitmap and emit
  press/release edges; multiple simultaneous buttons are possible.

#### Complete button map

Encoder push buttons (IDs 8..19):

| ID | Name | ID | Name |
|---:|---|---:|---|
| 8 | `Y_LIFT_BUTTON` | 14 | `COLOR_BOOST_BUTTON` |
| 9 | `Y_GAMMA_BUTTON` | 15 | `SHADOWS_BUTTON` |
| 10 | `Y_GAIN_BUTTON` | 16 | `HIGHLIGHTS_BUTTON` |
| 11 | `CONTRAST_BUTTON` | 17 | `SATURATION_BUTTON` |
| 12 | `PIVOT_BUTTON` | 18 | `HUE_BUTTON` |
| 13 | `MID_DETAIL_BUTTON` | 19 | `LUM_MIX_BUTTON` |

Function buttons (IDs 20..59):

| ID | Name | ID | Name |
|---:|---|---:|---|
| 20 | `AUTO_COLOR` | 40 | `SELECT` |
| 21 | `OFFSET` | 41 | `RESET_LIFT` |
| 22 | `COPY` | 42 | `RESET_GAMMA` |
| 23 | `PASTE` | 43 | `RESET_GAIN` |
| 24 | `UNDO` | 44 | `ADD_NODE` |
| 25 | `REDO` | 45 | `ADD_WINDOW` |
| 26 | `DELETE` | 46 | `ADD_KEYFRAME` |
| 27 | `RESET` | 47 | `PREV_STILL` |
| 28 | `BYPASS` | 48 | `NEXT_STILL` |
| 29 | `DISABLE` | 49 | `PREV_KEYFRAME` |
| 30 | `USER` | 50 | `NEXT_KEYFRAME` |
| 31 | `LOOP` | 51 | `PREV_NODE` |
| 32 | `SPECIAL_LEFT` | 52 | `NEXT_NODE` |
| 33 | `SPECIAL_RIGHT` | 53 | `PREV_FRAME` |
| 34 | `PLAY_STILL` | 54 | `NEXT_FRAME` |
| 35 | `WIPE_STILL` | 55 | `PREV_CLIP` |
| 36 | `GRAB_STILL` | 56 | `NEXT_CLIP` |
| 37 | `H_LITE` | 57 | `BACKWARD_PLAY` |
| 38 | `VIEWER` | 58 | `FORWARD_PLAY` |
| 39 | `CURSOR` | 59 | `STOP` |

### 3.2 Report `0x05` — trackballs and wheels (37 bytes) `[VERIFIED]`

```text
byte 0:     0x05
byte 1:     0x00 (reserved)
bytes 2..36: 9 signed 24-bit little-endian values, 4-byte stride:
             value(i) = int24le(report[2 + 4*i : 5 + 4*i])   for i = 0..8
             byte (5 + 4*i) is padding for i < 8; last value uses bytes 34..36
```

- Each value is a **relative movement delta** for this report, in signed 24-bit two's
  complement little-endian.
- Values have 4 fractional bits: **divide raw value by 16.0** to get units.
  - `f0 ff ff` = `-16` → `-1.0` unit.
  - `10 00 00` = `+16` → `+1.0` unit.
- Zero means no motion on that axis. Multiple axes may move in the same report.
- Accumulate deltas into application-level position if needed; the device reports
  movement, not absolute position.

#### Axis layout (3 trackballs × X, Y, wheel)

| Trackball | X group | Y group | Wheel group | Byte offsets X / Y / wheel |
|---|---:|---:|---:|---|
| LEFT (shadows) | 0 | 1 | 2 | 2 / 6 / 10 |
| CENTER (midtones) | 3 | 4 | 5 | 14 / 18 / 22 |
| RIGHT (highlights) | 6 | 7 | 8 | 26 / 30 / 34 |

All 9 axes were observed to produce changes in real captures, including the centre
wheel and the right trackball. Older community notes claiming those were non-functional
were wrong.

Sign convention: raw values are reported as-is; a host application may invert an axis
if its coordinate system requires it (for example UI X mapping).

### 3.3 Report `0x06` — rotary encoders (65 bytes) `[VERIFIED]`

```text
byte 0:      0x06
bytes 1..48: 12 signed 32-bit little-endian values, 4-byte stride:
             value(i) = int32le(report[1 + 4*i : 5 + 4*i])   for i = 0..11
bytes 49..64: 16 zero padding bytes
```

> **CRITICAL:** each `value(i)` is a **signed relative delta for this report**, not an
> absolute counter.

- Divide by **360** to get ticks: `ticks = raw / 360`. Observed values are multiples of
  360, e.g. `c8 fb ff ff` = `-1080` = `-3` ticks.
- Decode by **summing** ticks into a cumulative value per encoder for each report:
  `encoder_total[i] += delta_ticks`. Do **not** subtract the previous report's value;
  values bounce up and down as the user accelerates/decelerates, and differencing them
  produces random-looking jumps.
- Clockwise rotation produces positive deltas; counter-clockwise produces negative
  deltas. Idle/stationary reports contain zeros.
- Reports are delivered as state changes / periodic snapshots; all 12 fields are
  present in each `0x06` report, with zero for encoders that did not move.

#### Encoder index map

| Index | Name | Index | Name |
|---:|---|---:|---|
| 0 | `Y_LIFT` | 6 | `COLOR_BOOST` |
| 1 | `Y_GAMMA` | 7 | `SHADOWS` |
| 2 | `Y_GAIN` | 8 | `HIGHLIGHTS` |
| 3 | `CONTRAST` | 9 | `SATURATION` |
| 4 | `PIVOT` | 10 | `HUE` |
| 5 | `MID_DETAIL` | 11 | `LUM_MIX` |

Each encoder also has a push button: see Report `0x02`, IDs 8..19 in the same order
(index 0 ↔ button 8, ..., index 11 ↔ button 19).

### 3.4 Other input reports `[UNKNOWN]`

- Report `0x08` (e.g. `08 00 64`, short length) was seen during DaVinci Resolve
  startup as a status/echo-like packet. Purpose unknown.
- Any other report ID or short/unknown packet must be ignored safely (log raw hex
  optionally) without crashing or corrupting decoder state.

---

## 4. Output and feature reports

### 4.1 Global button illumination — feature report `0x03` `[VERIFIED]`

Background illumination (white button backlight) is controlled by HID **Feature**
report `0x03` with 2 data bytes (3 bytes total including report ID):

```text
[0x03, brightness, brightness]
```

Procedure:

1. Send the required secondary control feature report first:
   `[0x0a, 0x01]` (report ID `0x0a`, 1 data byte).
2. Send illumination with the same byte value in both data bytes:
   - on: `[0x03, b, b]` where `b` is **0..100**
   - off: `[0x03, 0x00, 0x00]`
3. While illuminated, refresh the command every ~20–30 seconds to prevent the panel
   from timing out.

**Brightness range is 0..100.** Values above ~100 on the hardware do not get
brighter — they wrap around (non-linear/cyclic behaviour). Clamp to 0..100 in any
host application. Initial/typical value: `100` (bright).

HID control-transfer equivalent on Linux/libusb:

```text
bmRequestType=0x21, bRequest=0x09 (SET_REPORT)
wValue=0x030a, wIndex=0x0002, data=[0x0a, 0x01]
wValue=0x0303, wIndex=0x0002, data=[0x03, b, b]   # or [0x03, 0x00, 0x00]
```

With hidapi: `SendFeatureReport([0x0a, 0x01])`, then
`SendFeatureReport([0x03, b, b])` (full buffers including report ID).

### 4.2 Secondary control — feature report `0x0a` `[VERIFIED]`

- Report ID `0x0a`, 1 data byte, total 2 bytes.
- Known working value: `[0x0a, 0x01]`.
- Sent before illumination changes; other values are `[UNKNOWN]` (they may affect
  lighting modes, but this has not been verified).

### 4.3 Per-button colour indicator LEDs — output report `0x04` `[VERIFIED]`

Report `0x04` is an **output** report with 6 data bytes (7 bytes total including report
ID), forming a 48-bit bitmap:

```text
bit n  ->  payload[n / 8] & (1 << (n % 8))
payload = report[1..6]
```

Only 10 of the 48 bits were observed to light a visible LED; each mapped bit turns on
a fixed-colour indicator under a specific button. Bits are independent and additive:
setting several bits lights several LEDs simultaneously.

| Bit | Report bytes (hex) | Button | Button ID | Colour |
|---:|---|---|---:|---|
| 0 | `04 01 00 00 00 00 00` | `BYPASS` | 28 | red |
| 1 | `04 02 00 00 00 00 00` | `USER` | 30 | green |
| 2 | `04 04 00 00 00 00 00` | `OFFSET` | 21 | green |
| 3 | `04 08 00 00 00 00 00` | `DISABLE` | 29 | red |
| 4 | `04 10 00 00 00 00 00` | `SPECIAL_LEFT` | 32 | green |
| 5 | `04 20 00 00 00 00 00` | `SPECIAL_RIGHT` | 33 | green |
| 6 | `04 40 00 00 00 00 00` | `PLAY_STILL` | 34 | green |
| 7 | `04 80 00 00 00 00 00` | `WIPE_STILL` | 35 | green |
| 8 | `04 00 01 00 00 00 00` | `H_LITE` | 37 | green |
| 10 | `04 00 04 00 00 00 00` | `CURSOR` | 39 | green |

- All 10 mapped LEDs on: `04 ff 05 00 00 00 00` (verified visually: all ten light).
- All colour indicators off: `04 00 00 00 00 00 00`.
- Bits `9` and `11..47` produced no visible change in camera-based bit sweeps; they may
  be reserved or control non-LED internal state.
- Each key's colour is fixed (red or green); this report is an on/off bitmap, not an
  arbitrary RGB colour selector.

### 4.4 Other output/feature reports `[UNKNOWN]`

| Report | Type | Data bytes | Notes |
|---:|---|---:|---|
| `0x02` | Output | 8 | Output copy of the 64-bit button mask; effect not verified (DaVinci sent all-zero once). |
| `0x01` | Feature | 7 | Present in descriptor; probably configuration/string; not tested. |
| `0x07` | Feature | 5 | Present in descriptor; unknown. |
| `0x08` | Feature/Input | 1 (+input) | Short report `08 00 64` seen at startup; unknown. |
| `0x09` | Feature | 32 | Present in descriptor; unknown. |

Do not assume these are safe to write arbitrary data to; test with caution if at all.

---

## 5. Decoder algorithm

A pure, stateful decoder is sufficient. It should:

1. Validate `len(data) > 0`; take `reportID = data[0]`.
2. Append `{time, reportID, length, fullHex}` to a bounded raw-report ring buffer
   (for debugging/UI), including unknown IDs.
3. Dispatch by report ID:
   - `0x02`: if `len >= 9`, combine `data[1..8]` into a 64-bit bitmap. Compare with
     previous bitmap, emit press/release edges for IDs `8..59`, store new bitmap.
     (Only bits whose IDs are 8..59 matter.)
   - `0x05`: if `len >= 37`, for `i = 0..8`, read signed 24-bit little-endian at
     `2 + 4*i`, sign-extend 24→32/64, divide by `16.0`, store as delta for
     `(trackball = i/3, axis = i%3)`, and add to cumulative X/Y/Wheel.
   - `0x06`: if `len >= 49`, for `i = 0..11`, read signed int32 little-endian at
     `1 + 4*i`, compute `ticks = (raw + remainder[i]) / 360` with truncating integer
     division, keep `remainder[i] = raw + remainder[i] - ticks*360`, add `ticks` to
     cumulative encoder value, store `ticks` as latest delta. (With observed values
     multiples of 360 the remainder is always 0; the remainder makes sub-360 values
     behave gracefully if they ever appear.)
   - anything else: ignore for decoding.
4. Track latest deltas and whether an event occurred (non-zero deltas, button edges).
5. Never panic on short/unknown reports; a malformed packet is just ignored (it may
   still be recorded in the raw log).

Pseudo-code:

```text
state:
  prevButtonBits = 0
  encoderTotal[12] = 0
  encoderRemainder[12] = 0
  encoderDelta[12] = 0
  trackballTotal[3][3] = 0
  trackballDelta[3][3] = 0

feed(report):
  id = report[0]
  if id == 0x02 and len(report) >= 9:
      bits = uint64le(report[1..8])
      changed = bits XOR prevButtonBits
      for buttonId in 8..59:
          if changed has bit buttonId:
              emit press if bits has bit buttonId else release
      prevButtonBits = bits
  else if id == 0x05 and len(report) >= 37:
      for i in 0..8:
          raw = int24le(report[2+4*i .. 4+4*i])
          units = raw / 16.0
          tb = i / 3; axis = i % 3
          trackballDelta[tb][axis] = units
          trackballTotal[tb][axis] += units
  else if id == 0x06 and len(report) >= 49:
      for i in 0..11:
          raw = int32le(report[1+4*i .. 4+4*i])
          total = raw + encoderRemainder[i]
          ticks = trunc(total / 360)
          encoderRemainder[i] = total - ticks*360
          encoderDelta[i] = ticks
          encoderTotal[i] += ticks
  else:
      ignore for state; raw log only
```

### 5.1 Reset / reconnect semantics

- On disconnect, keep or clear cumulative values according to the host application;
  at minimum reset latest deltas to zero.
- If the device is reconnected, do not treat initial frames as continuation of stale
  state for buttons: adopt the first button bitmap without emitting fake edges if
  desired. Encoder deltas are self-contained; zero frames are harmless.
- On a user-requested reset: zero cumulative encoder totals, encoder remainders,
  trackball totals, and latest deltas; keep connection/illumination state.

---

## 6. Test vectors

All reports include the report ID as byte 0. Multi-byte integers are little-endian.

### 6.1 Buttons

| Input bytes | Expected |
|---|---|
| `02 00 00 00 01 00 00 00 00` | byte offset 4, bit 0 → button ID `32` (`SPECIAL_LEFT`) pressed; all others unchanged/released relative to previous bitmap |
| `02 00 00 00 00 00 00 00 00` | all buttons released |

### 6.2 Trackballs (report `0x05`, 37 bytes)

| Bytes (first 16 shown; remaining 21 zero unless noted) | Expected |
|---|---|
| `05 00 00 00 00 00 00 00 00 00 10 00 00 00 00 00` | group 2 (LEFT wheel) = `+16/16 = +1.0`; all other axes 0 |
| `05 00 f0 ff ff 00 ...` (37 bytes, group 0 bytes 2..4 = `f0 ff ff`) | LEFT X = `-16/16 = -1.0` |
| `05 00 00 00 00 00 00 00 00 00 00 00 00 00 20 00 00 ...` | group 3 (CENTER X, offset 14) raw `0x20 = +32` → `+2.0` |

Full 37-byte template for the first row:

```text
05 00 00 00 00 00 00 00 00 00 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

### 6.3 Encoders (report `0x06`, 65 bytes)

Template: `06` + 44 zero bytes + 4-byte delta for encoder index 11 (offset 45) + 16
zero bytes. Only the nonzero field is shown below; all other fields are `00`.

| Field bytes at offset 45..48 | Raw int32 | Expected delta / cumulative behavior |
|---|---|---|
| `38 04 00 00` | `+1080` | LUM_MIX delta `+3` ticks; `total += 3` |
| `48 12 00 00` | `+4680` | LUM_MIX delta `+13` ticks; if previous row was applied, total `16` (do **not** compute `13-3`) |
| `60 fa ff ff` | `-1440` | LUM_MIX delta `-4` ticks |
| `e8 ea ff ff` | `-5400` | LUM_MIX delta `-15` ticks |
| `50 19 00 00` | `+6480` | LUM_MIX delta `+18` ticks |

Encoder index 0 (Y_LIFT) uses offset `1..4`; index `i` uses offset `1+4*i`.
For example a report with index 0 delta `-1080` has bytes at offset 1..4:
`c8 fb ff ff` → delta `-3` ticks.

### 6.4 Illumination

| Action | Feature report (full buffer incl. ID) | Expected |
|---|---|---|
| Secondary prerequisite | `0a 01` | accepted before illumination change |
| Illumination on, brightness 100 | `03 64 64` | white backlight on (bright) |
| Illumination off | `03 00 00` | backlight off |
| Brightness 80 | `03 50 50` | brightness clamped within 0..100 |

### 6.5 Colour indicator LEDs (output report `0x04`)

| Output bytes | Expected |
|---|---|
| `04 01 00 00 00 00 00` | bit 0 → `BYPASS` red LED on |
| `04 04 00 00 00 00 00` | bit 2 → `OFFSET` green LED on |
| `04 00 04 00 00 00 00` | bit 10 → `CURSOR` green LED on |
| `04 ff 05 00 00 00 00` | bits 0,1,2,3,4,5,6,7,8,10 → all 10 mapped LEDs on |
| `04 00 00 00 00 00 00` | all colour LEDs off |

---

## 7. Verification methodology (summary)

- **USB capture analysis:** usbmon capture parsed to extract report IDs, lengths,
  bitmaps and control transfers (example report sizes: buttons 9 bytes, trackballs 37,
  encoders 65).
- **HID report descriptor:** read from IOKit to confirm report IDs, sizes and
  feature/output/input types.
- **Live interaction:** buttons pressed individually and in combinations, all three
  trackballs and their wheels moved, all 12 encoders rotated both directions (this is
  how the encoder "per-report delta" semantics and brightness wrap-around were
  discovered).
- **Camera sweep for Report `0x04`:** single-bit output reports sent while capturing
  horizontal 1920×1080 frames of the panel; frame differencing and connected-component
  analysis identified which button LED lit and its colour (red/green) for bits
  0..47. All-off state was restored after each bit; all-mapped-on state was verified
  photographically.

Reproduction requires a real panel; always restore all-off illumination/colour state
when finishing experiments.

---

## 8. Known unknowns and open questions

- Report `0x04` bits `9` and `11..47`: no visible effect detected; could be reserved,
  internal state, or drive LEDs not visible from the tested camera angle.
- Output report `0x02` (8 data bytes): descriptor defines an output copy of the 64-bit
  button mask; effect unverified.
- Feature reports `0x01`, `0x07`, `0x08`, `0x09`: fields exist in the descriptor;
  semantics unknown. Feature `0x08`/`0x09` may relate to display/status data.
- Feature `0x03` second byte: sent equal to brightness in all working tests; whether
  different values control another zone or colour mode is unverified. Brightness
  >100 wraps/cycles.
- Feature `0x0a` values other than `0x01`: unknown.
- Exact physical unit of encoder ticks (`raw/360`) relative to one mechanical detent
  is not documented; the safe interpretation is that raw values are per-report deltas
  and cumulative `raw/360` is monotonic with rotation direction.
- Firmware version dependency: behaviour was observed on one retail unit/firmware;
  other revisions may differ.

---

## 9. Legal and safety notes

- This is **unofficial, reverse-engineered documentation** provided solely for
  **educational and research purposes**. It is not a specification from Blackmagic
  Design and may be inaccurate or incomplete.
- No warranty, express or implied, is given. Use at your own risk. The authors are not
  liable for any damage, data loss, or voided warranties resulting from use of this
  information.
- Do not use this document to misrepresent compatibility, to create official-looking
  documentation, or to imply endorsement by Blackmagic Design.
- Blackmagic Design, DaVinci Resolve, and related marks are trademarks or registered
  trademarks of their respective owners.
- When experimenting, avoid sending undocumented feature/output reports with arbitrary
  payloads to hardware you rely on; start with known-safe commands and restore
  illumination/colour LEDs to a neutral state.

---

## 10. Document history

| Date | Change |
|---|---|
| 2026-12 | Initial public draft: HID transport, input reports `0x02`/`0x05`/`0x06`, illumination `0x03`/`0x0a`, verified Report `0x04` colour LED map, decoder rules and test vectors. |
