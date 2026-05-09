# PcapNG Format Guide

PcapNG (Next Generation) was designed to overcome limitations in the original libpcap file format, such as the inability to store packets with different link layer types. PcapNG has been the default save-file format for Wireshark since 2012.

## File Structure Fundamentals

All blocks in a PcapNG file follow a common structure:

**Block Type** → **Block Total Length** → **Block Body** → **Redundant Block Total Length**

### Alignment Requirements
All blocks in a PcapNG file must be aligned to a 32-bit boundary. If the length of the captured data is not divisible by 4 bytes, the block must be padded with zero-valued bytes called *alignment octets*.

### Typical File Layout
```mermaid
graph LR
    SHB[Section Header Block] --> IDB[Interface Description Block]
    IDB --> EPB1[Enhanced Packet Block]
    EPB1 --> EPB2[Enhanced Packet Block]
    EPB2 --> EPB3[Enhanced Packet Block]
    EPB3 --> More[...]
    
    style SHB fill:#e1f5ff
    style IDB fill:#fff9e1
    style EPB1 fill:#e8f5e9
    style EPB2 fill:#e8f5e9
    style EPB3 fill:#e8f5e9
```

## Block Types
Each PcapNG block begins with a 32-bit block type field that identifies the structure and purpose of the block. Blocks can contain metadata, packet data, or auxiliary information used by capture and analysis tools.
- **0x0a0d0d0a** - Section Header Block (note: the SHB code is palindromic in byte sequence)
- **0x00000001** - Interface Description Block (IDB)
- **0x00000002** - Packet Block (obsolete in current IETF specification)
- **0x00000003** - Simple Packet Block (SPB)
- **0x00000004** - Name Resolution Block (NRB)
- **0x00000005** - Interface Statistics Block (ISB)
- **0x00000006** - Enhanced Packet Block (EPB)

Modern capture workflows, including Wireshark and usbmon-based pipelines, primarily use SHB, IDB, and EPB structures. In practice, most USB capture and reconstruction workflows only require interpretation of these three blocks.

---

## Section Header Block (SHB)
A PcapNG file must begin with a Section Header Block (SHB). Multiple SHBs may exist within a single file, with each new SHB defining a separate section. 

### Structure

1. **Block Type** (4 bytes) → `0x0a0d0d0a` (note: palindromic identifier, useful for detecting byte order)
2. **Block Total Length** (4 bytes) → 32-bit unsigned int indicating total size of SHB
3. **Byte Order Magic** (4 bytes) → `0x1a2b3c4d`, used to determine byte endianness
   - Big-endian: `1a 2b 3c 4d`
   - Little-endian: `4d 3c 2b 1a`
   - So if the byte sequence appears as `4d 3c 2b 1a`, the section uses little-endian byte order
4. **Major Version** (2 bytes) → `0x0001`
5. **Minor Version** (2 bytes) → `0x0000`
6. **Section Length** (8 bytes) → 64-bit signed int specifying the length of the current section. An unspecified section length is typically represented as `0xffffffffffffffff` (-1)
7. **Options** (variable length) → Optional metadata describing the hardware, operating system, and capture application used during packet acquisition
8. **Trailing Block Total Length** (4 bytes) → Duplicate of the earlier block length field, used for structural validation during parsing

---

## Interface Description Block (IDB)

An Interface Description Block contains metadata describing the capture interface associated with subsequent packet data. A PcapNG file includes one IDB for each interface used to capture packets.

Although IDBs are commonly located immediately after the Section Header Block, additional IDBs may appear later in the file as new capture interfaces are introduced. Packet blocks must reference a previously defined IDB through their interface identifier.

### Structure

1. **Block Type** (4 bytes) → `0x00000001`
2. **Block Total Length** (4 bytes) → 32-bit unsigned int indicating total size of IDB
3. **Link Type** (2 bytes) → Defines the link-layer type associated with captured packet data (e.g., Ethernet, WiFi, USB) **Critical for determining how to parse packet data.**
4. **Reserved** (2 bytes) → `0x0000`
5. **Snap Length** (4 bytes) → 32-bit int indicating the maximum packet size that can be stored without truncating packet data
6. **Options** (variable length) → Contains metadata about the network interface (e.g., interface name, IP address, MAC address, timestamp resolution via `if_tsresol`)
7. **Trailing Block Total Length** (4 bytes) → Duplicate of the earlier block length

---

## Packet Blocks
There are three block types defined by the IETF specification that can be used to store packets: packet block, simple packet block, and enhanced packet block. The original Packet Block has been marked obsolete in the current specification, while the SPB provides only minimal packet storage functionality and lacks support for extended metadata.

In modern capture workflows, the EPB is the primary block type used for packet storage in PcapNG files.

### Enhanced Packet Block (EPB) Structure

1. **Block Type** (4 bytes) → `0x00000006`
2. **Block Total Length** (4 bytes) → 32-bit unsigned int indicating total size of EPB
3. **Interface ID** (4 bytes) → Refers to a particular IDB by its implicit zero-indexed position in the current section. The first IDB defined in a section has Interface ID `0x00000000`, the second `0x00000001`, etc.
4. **Timestamp (Upper)** (4 bytes) → Upper 32 bits of the 64-bit timestamp
5. **Timestamp (Lower)** (4 bytes) → Lower 32 bits of the 64-bit timestamp
6. **Captured Packet Length** (4 bytes) → Number of bytes of packet data actually stored in the EPB
7. **Original Packet Length** (4 bytes) → Original size of the packet before any truncation or snapshot limiting
8. **Packet Data** (variable length) → Captured packet data stored exactly as provided by the capture interface (padded to 32-bit boundary if necessary)
9. **Options** (variable length) → Optional packet-level metadata
10. **Trailing Block Total Length** (4 bytes) → Duplicate of the earlier block length

### Timestamp Interpretation

The two 32-bit timestamp fields combine to form a single 64-bit timestamp value. The upper 32 bits are stored first, followed by the lower 32 bits. Timestamp resolution is determined by the associated IDB, typically through the `if_tsresol` option, and may represent units such as microseconds or nanoseconds relative to the Unix epoch (00:00:00 UTC, January 1, 1970).

**Example:** With microsecond resolution (10^-6), a 64-bit value of `1609459200000000` represents 2021-01-01 00:00:00 UTC.

---

## Common Implementation Considerations

### Error Handling
Robust PcapNG parsers should gracefully handle:
- Truncated or incomplete blocks
- Invalid block type identifiers
- Mismatched block length fields
- References to undefined Interface IDs

### Critical Parsing Steps
1. **Always check the Byte Order Magic** in the SHB before parsing subsequent fields
2. **Extract and store the Link Type** from each IDB to properly interpret packet data
3. **Validate block length fields** match the trailing length for structural integrity
4. **Handle padding bytes** when calculating actual data boundaries

---

## References

### Official Specifications
- [PCAPNG File Format Specification (IETF Draft)](https://www.ietf.org/archive/id/draft-tuexen-opsawg-pcapng-02.html) – Official specification document
- [USBPcap Capture Format Documentation](https://desowin.org/usbpcap/captureformat.html) – USB-specific PcapNG implementation details

### Educational Resources
- [Understanding PcapNG](https://pcapng.com/) – Educational resource on PcapNG format internals

---
*This documentation was reviewed and formatted with assistance from Claude (Anthropic), an AI writing assistant.*