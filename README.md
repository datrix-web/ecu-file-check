# ECU file check (free, in the browser)

A workshop reads a file off a car. The file has no label. Nobody knows which ECU family it is, whether it has already been modified, or whether the checksum still matches. Everything after that is guesswork, and guessing costs a flash, sometimes an ECU.

This project is the free first step: a page that reads an ECU binary **locally in the browser** and reports its fingerprint, the family it appears to belong to, and the checksum state. No upload, no account, no send button.

**Tool:** https://datrix-web.github.io/ecu/send/

**Reel (30s, no sound needed):** https://datrix-web.github.io/media/datrix-ecu-reel.mp4

## Coverage, honestly

| What | Count |
| --- | --- |
| Reference catalogue | 8,556 file rows across 47 brands |
| Fingerprint library | 7,477 hashes |
| Rows flagged as original (stock) files | 3,865 |
| Rows still unknown | 3,588 |
| Rows with a checksum routine implemented | 68 of 8,556 |

The last row is the one that matters. A checksum routine only works for a family whose algorithm is implemented. If a file falls outside those families, the answer is "not supported", said immediately, with no charge.

## What it does not do

- It does not tune a file in the browser. Nothing is written to the binary there.
- It is not a universal checksum tool.
- It is not a VIN decoder. A family match is not a car identification.

## If a file needs work

That part is manual and separate: send the original read, and the family and fingerprint are checked before anything else. Unsupported families are declined up front.

Start at https://datrix-web.github.io/ecu/send/
