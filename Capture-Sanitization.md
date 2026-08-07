# Capture Sanitization

How to take a raw usbmon capture and make it safe to commit to this repository.

**Raw captures are never committed.** Not to a branch, not temporarily, not in a
commit you plan to amend. Git keeps them.

## What a raw capture contains that you did not intend to publish

A usbmon capture must be taken **bus-only** if it is to include enumeration,
because a device's address changes as it enumerates. Bus-only means the file
records every device on that bus for the whole session. Concretely:

- **Other people's traffic.** Keyboards and pointing devices on the same bus put
  keystrokes and cursor movement in your file.
- **Device serial numbers.** USB string descriptors are read on every
  enumeration. A serial identifies one physical unit, not a model.
- **Operator identifiers.** Vendor protocols carry more than you expect. The
  Goodix reader transmits an fprintd print id of the form
  `FP1-<date>-<n>-<template>-<username>` — the Linux username of whoever
  operated the device, plus the date of enrollment.
- **Stale device memory.** Devices pad transfers with whatever was in the
  buffer. Content can appear *past* the length the message declares.

## Rules

1. **Never change a payload's length.** `decode_urb` validates the usbmon
   header's declared `captured_length` against the bytes actually present, so
   truncation produces a file this project refuses to load. In particular,
   **do not use `editcap -s`**. Redact in place, same length.
2. **Do not recompute checksums over redacted data.** A stale CRC is a visible
   signal that bytes are synthetic. A repaired one makes fabricated data
   indistinguishable from genuine data.
3. **Never hardcode a sensitive string** in a script, a commit message, a test,
   or a wiki page. `tools/sanitize_capture.py` takes them as arguments for this
   reason. Write `--redact-string "$(whoami)"`, not the username.
4. **Prefer `bsu-tool sniff` over `tshark`/`dumpcap`** for recording. Our writer
   emits no Section Header options; dumpcap writes `shb_hardware`, `shb_os` and
   `shb_userappl`, which carry the hostname and OS build.
5. **Redact to end-of-record**, not to the declared body length, wherever a
   structure is sensitive.

## Procedure

### 1. Survey before you change anything

Load the raw capture and list what is in it:

```python
from pathlib import Path
from bsu_tool.session import Session
session = Session()
capture = session.load(Path("raw.pcapng"))
for device in session.list_devices():
    print(device.device_id, device.descriptor_summary,
          [(e.address, e.packet_count) for e in device.endpoints_seen])
```

Every `device_id` that is not your target is a candidate for removal. Note that
one physical device appears at several addresses if it was replugged, plus
address 0 for the enumeration phase — keep all of them.

### 2. Sweep for strings

Search every payload for ASCII and UTF-16LE runs. This is what finds the serial
and the operator identifiers, and it is not optional — opcode-driven redaction
alone will miss identifiers that appear in messages you did not classify as
sensitive.

```python
import re
seen = {}
for i, r in enumerate(capture.records):
    for m in re.finditer(rb"[\x20-\x7e]{4,}", r.data or b""):
        seen.setdefault(m.group().decode(), []).append(i)
    for m in re.finditer(rb"(?:[\x20-\x7e]\x00){4,}", r.data or b""):
        seen.setdefault(m.group().decode("utf-16le"), []).append(i)
for text, idxs in sorted(seen.items(), key=lambda kv: -len(kv[1])):
    print(len(idxs), repr(text), "first@", idxs[0])
```

Distinguish **unit-identifying** strings (serial numbers, usernames, template
ids) from **model-identifying** strings (firmware version, sensor part number,
OEM name). Model strings are device context this tool exists to surface — keep
them. Unit strings go.

### 3. Find the sensitive structure

If the device has a documented protocol, use it. For the Goodix MOC reader,
libfprint's [`goodix_proto.h`](https://gitlab.freedesktop.org/libfprint/libfprint/-/blob/master/libfprint/drivers/goodixmoc/goodix_proto.h)
gives the 8-byte `pack_header` and the `template_format_t` layout, which is what
makes surgical redaction possible instead of blanket zeroing.

Verify the layout against your own bytes before trusting it. For the Goodix
header, byte 7 must equal byte 6 XOR 0xFF (`crc8` / `rev_crc8`) and bytes 4–5
must be a plausible little-endian length.

Blanket-zeroing everything over some size threshold is the wrong instinct: on
this device it would have destroyed the firmware version, the sensor
configuration, and the per-scan quality metrics while leaving the actual
identifier — which lived in a *small* field — untouched.

### 4. Run the sanitizer

```bash
python tools/sanitize_capture.py raw.pcapng out.pcapng \
  --bus 1 --keep-device 0 --keep-device 19 --keep-device 20 --keep-device 21 \
  --redact-string "$(whoami)" --redact-string DEVICEUNIQUEID \
  --zero-after-anchor 650043:3
```

Three passes are device-independent and always run: device filter,
string-descriptor replacement, and a content sweep as a backstop. It then
reloads its own output and exits non-zero if any sensitive string survived.
**A non-zero sweep count is a signal, not a success:** it means the structural
rules missed something and you should understand what before shipping the file.

`--zero-after-anchor HEX:KEEP` is the opt-in structural pass, and it is the only
part that encodes one vendor's protocol. It zeroes from `KEEP` bytes past the
pattern's end through end-of-record, skipping endpoint 0. `650043:3` is the
Goodix `template_format_t` rule — note the `0x43` marker is *inside* the
pattern, so the keep count covers only type/finger_index/pad0.

Running the sanitizer against an already-sanitized capture reproduces it byte
for byte, so a reviewer can verify the published file without ever seeing the
raw one.

### 5. Verify

```python
session = Session()
capture = session.load(Path("out.pcapng"))
print(session.validate() or "clean")
enumeration = session.get_enumeration("dev_001_021")
print(enumeration.is_complete, enumeration.serial_number)
```

Check that the enumeration is still complete, that the rewritten serial
descriptor still *parses* (a `None` means you corrupted it rather than replaced
it), and that no unintended device remains.

### 6. Re-derive markers last

Dropping devices renumbers every packet. Any marker index computed against the
raw capture is wrong for the sanitized one. Derive markers **after**
sanitization, against the file that will actually ship.

## Marker provenance

Markers are session state held in memory; the pcap-ng format has nowhere to put
them. Ship them as a JSON sidecar next to the capture, and record where each
boundary came from. Boundaries derived from the driver's own output (fprintd
stage results, verify start/result lines) are stronger evidence than an
analyst's keystroke, and a reader deserves to know which they are looking at.

Anchor a start marker on the last packet **before** the action and an end marker
on the first packet **after** it — `packets_between_markers` excludes both
anchors, so anchoring on the action itself silently clips its first and last URB.

## Worked example

See `test_data/captures/README.md` for the full record of what was removed from
`goodix_enroll_verify_sanitized.pcapng` and why.
