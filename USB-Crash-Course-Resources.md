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

| Team Member | Key Takeaway | Resource Used |
|-------------|-------------|---------------|
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |