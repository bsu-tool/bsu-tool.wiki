# USB Crash Course Resources

## Why This Matters

Bart said at our kickoff meeting that everyone on the team should do a USB crash course early. Understanding USB basics is essential for working on BSU-tool. His exact words were roughly: "go find your own USB stuff and do a USB crash course - it's really not that complicated and I'm happy to answer questions but honestly Claude will probably give you better answers than I will."

## Key Concepts to Learn

### Device Descriptors
Every USB device identifies itself to the host using descriptors. The device descriptor contains basic info like vendor ID, product ID, and device class. This is how Linux knows what driver to load. When you run lsusb on Linux you are reading device descriptor information.

### USB Device Classes
Standard classes include HID (keyboards, mice), Mass Storage (USB drives), Audio, CDC (serial ports), and Video. BSU-tool targets devices that do NOT use standard classes - devices with vendor specific protocols that communicate in ways defined only by the manufacturer.

### Transfer Modes
- **Bulk** — Large amounts of non-time-sensitive data. High bandwidth, low priority. Used for mass storage. Most relevant to BSU-tool.
- **Interrupt** — Small amounts of data with very low latency. Used for keyboards and mice. Also relevant to BSU-tool.
- **Isochronous** — Time sensitive streaming data. Used for audio and video. Explicitly out of scope for BSU-tool.
- **Control** — Used for device setup and configuration. Every USB device has a control endpoint. Relevant to BSU-tool.

### USB Request Blocks (URBs)
URBs are the fundamental unit of USB communication. Every message between a USB device and the computer is packaged as a URB. BSU-tool reads and decodes URBs from capture files.

### usbmon
Built in Linux subsystem that captures USB traffic like a security camera. Records every message between a USB device and the computer. Wireshark or tshark can save these recordings as pcap-ng files. This is how we generate our test captures.

### pcap-ng
The file format that usbmon produces. BSU-tool reads these files and decodes them into structured human readable output.

### Vendor Specific Protocols
Devices that do not follow standard USB device classes communicate using protocols defined by the manufacturer. These protocols are often undocumented. Reverse engineering them is exactly what BSU-tool is designed to help with.

## Recommended Resources

| Resource | Link | Why It Matters |
|----------|------|----------------|
| USB in a NutShell (Chapters 1-5) | https://www.beyondlogic.org/usbnutshell/usb1.shtml | Bart specifically recommended this. Most accessible introduction to USB. Start here. |
| USB 2.0 Specification (Chapters 8 and 9) | https://www.usb.org/document-library/usb-20-specification | Normative reference. Chapter 8 is Wire Protocol, Chapter 9 is Device Framework. Use when you need precision. |
| MCP Specification | https://modelcontextprotocol.io | Background on the Model Context Protocol we are building. Read before Milestone 2. |
| usbrevue on GitHub | https://github.com/psychon/usbrevue | Prior art Python project for USB pcap analysis. Useful reference for URB field layouts and pcap parsing approaches. |
| Linux Kernel USB Driver Writing Guide | https://docs.kernel.org/driver-api/usb/writing_usb_driver.html | Official kernel docs on how USB drivers work in Linux. Helpful for understanding what we are analyzing. |
| pcap-ng Format Documentation | https://wiki.wireshark.org/Development/PcapNg | Wireshark wiki documentation on the pcap-ng file format BSU-tool will parse. |
| MCP Python SDK | https://github.com/modelcontextprotocol/python-sdk | The SDK we will use to build our MCP server. Has example servers worth looking at. |

## Focus Areas for Our Project

Based on the proposal and Bart's guidance, prioritize learning these in order:

1. What is a URB and what fields does it have
2. Difference between Control, Bulk, and Interrupt transfers
3. How to make a USB capture using Wireshark or tshark against usbmon on Linux
4. What a pcap-ng file looks like and how it is structured
5. What vendor specific protocols are and why they are hard to reverse engineer

## Team Learning Notes

Add your notes here as you learn. What did you find useful, what was confusing, what did Claude explain well. This helps everyone and feeds into our documentation requirements.

| Team Member | Topic | Key Takeaway | Resource Used |
|-------------|-------------|---------------|---------------|
| Trevor | Endpoints | USBs have up to 16 endpoint numbers (0-15), but each number can have two endpoint addresses - one for each direction. EP0 is the control endpoint. It is special because it allows bidirectional communication in a single request. It is used for device config, reading device descriptors, setting device states, and vendor-specific commands. EP0 uses endpoint address 0x00 (OUT: host→device) and 0x80 (IN: device→host). All other endpoint addresses are 0x01→0x0F for OUT (host→device) and 0x81→0x8F for IN (device→host). For example, endpoint 4 can use address 0x04 (OUT) and/or 0x84 (IN), depending on what the device implements. | Claude-Code |
| Trevor | URB |   A URB is a host-side data structure (like a class object) that the host creates for every USB transfer. It has fixed fields including urb_id, timestamp, urb_type (submit or complete), transfer_type, endpoint, device, status, length, and payload. When the host needs data from a device, it creates a new URB, sets the metadata fields (endpoint, direction, transfer type), and allocates an empty payload buffer. The host then polls the device with wire packets. The device responds with wire packets containing data. The host receives this data from the wire and writes it into the URB's payload buffer, then updates the status field to mark it complete. The host copies the payload data to the application, which uses the endpoint and payload bytes to determine what action to take. Finally, the host frees the URB. The device never sees or touches URBs—they exist only in the host's kernel memory. usbmon passively snapshots these URBs (at submit and complete) and saves them to a pcap file. | Claude-Code |
| Trevor | Wire packets | Communication is done through electrical voltage patterns on the USB cable wires (1 and 0). These electrical signals represent three packet types: TOKEN (host request), DATA (payload), and HANDSHAKE (acknowledge). The host's USB controller hardware decodes these voltage patterns, and the kernel uses the decoded information to fill URB fields. Wire packets are purely electrical signals—the device sends voltage changes, not data structures. | Claude-Code |
| Alicia | PcapNG | PcapNG "Pcap Next Generation" is the latest capture file format used by Wireshark. It's a sequence of typed blocks, with each block consisting of a similar outer frame/structure. This outer frame, common to each block, consists of Block Type (4 bytes), Block Length (4 bytes), Block Body (variable length, padded to 4 bytes), and Block Length (4 bytes). The last field (Block Length) is duplicated, allowing a parser to read the file backwards by subtracting it from the current position to find the start of the block. Every block in a pcap-ng file must start at a file offset that's a multiple of 4, and every block's total length must also be a multiple of 4. The fixed-size fields in each block are already 4-byte multiples by design. Padding only matters for variable-length fields — packet data, option values, and similar — whose natural length might be anything. Variable sized fields that aren't multiples of 4 bytes are padded with zeros to maintain the 4 byte (32-bit) alignment. Some core blocks in the pcapng file are the Section Header Block (marks the start of a section, contains "byte order magic" value which sets endianness and section length value), Interface Description Block (describes capture interface; includes the link-layer type, snap length, name, and timestamp resolution; multiple IDB's allow capturing from several interfaces in one file), and Enhanced Packet Block (the actual captured packets and most of the file; includes timestamp, interface ID, captured length, original length, packet data, and optional options). Other blocks include the Interface Statistics Block, Name Resolution Block, and Simple Packet Block. The USB Link-Layer Type found in the Interface Description Block may be one of two types in Linux: LINKTYPE_USB_LINUX (value 189, 48 byte URB header, an older format), or LINKTYPE_USB_LINUX_MMAPPED (value 220, 64-byte URB header, newer format with extra 16 bytes that carry interval, start_frame, xfer_flags and ndesc fields). Modern Linux uses mmaped format (220), which is what current Wireshark & tshark write. Additionally, each block can carry options (TLV-style key/value records for things like comments, hardware descriptions, OS info, or hash values). | Claude (and tcpdump.org and pcapng.com to check Claude's correctness). |
| Alicia | Transfer Types | Control transfers are bidirectional, used for configuration, status, and command operations. Every device must support them on endpoint 0. They have guaranteed delivery with error checking and a reserved portion of bus bandwidth. Used for descriptor reads, setting addresses, and class-specific requests. Control Transfers have a structured three-stage exchange: 1. SETUP stage - host sends an 8-byte setup packet describing the request), 2. DATA stage (optional) - data flows in either direction, 3. STATUS stage - handshake confirming completion. The 8-byte setup packet is the most parsed structure in USB; within it is the bmRequestType field (a bitfield that determines direction, type, and recipient). This is a critical part, as the type bits (bits 6-5) in the bmRequestType bitfield indicate whether it's standard, class, vendor, or reserved type. For our purposes, we want to see type=2 (vendor). Bulk transfers move large amounts of data with guaranteed delivery (retries on error) but no timing guarantees. They use whatever bandwidth is left after the other types. Ideal for printers, scanners, and mass storage where throughput matters but latency doesn't. There's no built-in framing here; whatever framing exists is part of the application-level protocol the device defines. for vendor protocols, we may often see patterns like: Host writes a command packet to bulk OUT endpoint -> Device responds on bulk IN endpoint with results. Interrupt transfers are misnamed: USB has no real interrupts. Instead, the host polls the endpoint at a guaranteed interval (1ms to 255ms on full-speed, microframes on high-speed). Small payloads, low latency, guaranteed delivery. Used for keyboards, mice, and other input devices. Vendor-specific devices often use an interrupt IN endpoint for asynchronous notifications (ie: "button was pressed", "measurement ready"). In a capture, we'll see a lot of these polls. Most return nothing of interest. The ones that return data are usually what matters. | Claude |
| Andrew | Standard Device Requests | USB defines eight Standard Device Requests — GET_STATUS, CLEAR_FEATURE, SET_FEATURE, SET_ADDRESS, GET_DESCRIPTOR, SET_DESCRIPTOR, GET_CONFIGURATION, and SET_CONFIGURATION — each specified by a bmRequestType, bRequest, wValue, wIndex, wLength, and an optional data payload. The GET_STATUS request returns two bytes indicating whether the device is self-powered (D0) or bus-powered, and whether remote wakeup is enabled (D1), which allows the device to wake the host during suspend. The CLEAR_FEATURE and SET_FEATURE requests toggle boolean features on the device, with the only two valid feature selectors at the device level being DEVICE_REMOTE_WAKEUP (0x01), which controls that remote wakeup capability, and TEST_MODE, which puts the device into various test conditions as further documented in USB Specification Revision 2.0. SET_ADDRESS is used during enumeration to assign the device a unique address — specified in wValue with a maximum value of 127 — and is notable because the device does not actually apply the new address until after the status stage completes, unlike every other request which must fully complete before the status stage. GET_DESCRIPTOR and SET_DESCRIPTOR are used to retrieve or write a descriptor specified by wValue, and importantly, a request for the configuration descriptor will return not just that descriptor but all associated interface and endpoint descriptors in a single response, though endpoint and interface descriptors cannot be accessed directly and individually through these requests; string descriptors additionally use wIndex to carry a Language ID for multi-language support. Finally, GET_CONFIGURATION returns a single byte indicating the device's current configuration state — zero meaning unconfigured and any non-zero value meaning configured — while SET_CONFIGURATION is used to enable a device by placing the desired configuration's bConfigurationValue in the lower byte of wValue. | Claude |
| | | |