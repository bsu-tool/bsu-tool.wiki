# USB Device Candidates

## Bart's Requirements from Kickoff Meeting

- USB low speed or full speed compatible: not USB 3.0 super speed
- Cheap
- Not too standardized:no HID, no mass storage, no audio
- Must have a Linux driver
- No big security requirements
- Vendor specific protocol preferred

## Research Approach

Bart's advice: find Linux device drivers for weird hardware first, then that tells you what hardware to buy. Look in the Linux kernel USB driver source for interesting vendor specific drivers and identify what hardware they support.

## Current Candidates

| Device | Link | Price | Availability | Notes |
|--------|------|-------|-------------|-------|
| SainSmart 4-Channel USB Relay | https://www.amazon.com/SainSmart-101-70-101-4-Channel-Relay-Module/dp/B0057OC5O8 | ~$15-20 | In stock on Amazon | Vendor specific protocol, Linux compatible, community has partially documented the protocol |
| Numato Lab 4-Channel USB Relay | https://numato.com/product/4-channel-usb-relay-module | ~$25-30 | Order direct from numato.com | Shows up as serial port on Linux, no driver needed, Python friendly |
| Numato Lab 8-Channel USB Relay | https://numato.com/product/8-channel-usb-relay-module | ~$35-40 | Order direct from numato.com | More channels, more interesting protocol |
| Numato Lab 1-Channel USB Relay | https://numato.com/product/1-channel-usb-powered-relay-module | ~$15 | Order direct from numato.com | Simplest possible device, good starting point |
| lctech-inc 1-Channel USB Relay (CH340 chip) | https://www.ebay.com/sch/i.html?_nkw=lctech+usb+relay+ch340 | ~$5-8 | eBay, ships from China | Uses CH340 USB to serial chip, vendor specific serial protocol, Linux ch341 driver built into kernel |
| RTL-SDR (RTL2832U) | need link | around $25 | need link to know |  uses an open source Linux driver (librtlsdr) |


## Recommendation

Get at least one Numato and one SainSmart so we have two different vendor protocols to analyze. This directly satisfies Milestone 2 requirement of validating against at least two reference devices. Numato devices should be ordered directly from numato.com rather than Amazon.

## Status

Primary test device CONFIRMED: Goodix fingerprint reader (USB 27c6:63ac, on Alicia's Dell), vendor-specific protocol, open-source driver (libfprint/goodixmoc) for ground truth. See the May 11 2026 Decisions-Log entry.

Secondary test device: 
| Device | Link | Price | Availability | Notes |
|--------|------|-------|-------------|-------|
| ChaosKey (Bart Massey / Keith Packard) | https://altusmetrum.org/ChaosKey/ | ~$40 | given to us to borrow, from Bart | Open-source USB true-RNG; open hardware+driver = excellent ground truth.|

Tertiary test device: TBD