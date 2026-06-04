<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Backlog Summary</h1>
<p><strong>Purpose:</strong> the committed, in-scope feature backlog including what's done and what's planned to meet the basic project requirements.</p>
<p><strong>Legend:</strong> <code>[x]</code> = complete · <code>[ ]</code> = not yet done. Items are grouped by milestone; features completed ahead of their nominal milestone are checked off in the milestone they belong to.</p>
<p><strong>Scope note:</strong> covers implemented work plus the planned features for Milestones 2, 3, and 4, ending with the proposal's stretch goals.</p>
<hr>
<h2>Rough timeline</h2>
<p>20-week plan, four five-week milestones. As of late May 2026 the team is roughly <strong>week 7 of 20 — mid-Milestone 2</strong>, with about <strong>3 months (~13 weeks) remaining</strong>. Calendar months are approximate.</p>

Milestone | Theme | Weeks | Approx. | Status
-- | -- | -- | -- | --
M1 | Foundation | 1–5 | through ~May | Complete
M2 | Session model & MCP interface | 6–10 | now → ~June | In progress
M3 | Protocol analysis | 11–15 | ~July → early Aug | Upcoming
M4 | Polish & delivery | 16–20 | ~Aug | Upcoming


<hr>
<h2>Milestone 1 — Foundation  <em>(Complete)</em></h2>
<p><strong>Project setup &amp; process</strong></p>
<ul>
<li>[x] Repository under MIT / Apache-2.0 dual license</li>
<li>[x] <code>CONTRIBUTING.md</code> — contribution guidelines (how to contribute, branch/PR workflow, local checks)</li>
<li>[x] CI on every PR: <code>pyright</code> (strict), <code>ruff</code> (lint + format), <code>pytest</code> with coverage</li>
<li>[x] GitHub Project board, issue/PR templates, label taxonomy, branch-name + label-sync automation</li>
<li>[x] Draft Software Requirements Specification (SRS) / user stories</li>
<li>[x] Architecture overview + MCP tool-interface design docs</li>
</ul>
<p><strong>Core parsing &amp; decoding</strong></p>
<ul>
<li>[x] pcap-ng reader — block-level (SHB / IDB / EPB / SPB / ISB), both byte orders, typed errors</li>
<li>[x] URB decoder — Control transfers</li>
<li>[x] URB decoder — Bulk transfers</li>
<li>[x] Unit + integration tests, including a real sanitized Goodix fingerprint-reader capture</li>
</ul>
<p><strong>Human-facing CLI</strong></p>
<ul>
<li>[x] <code>bsu-tool parse &lt;file.pcapng&gt;</code> — human-readable capture summary (devices, endpoints, packet counts)</li>
</ul>
<hr>
<h2>Milestone 2 — Session Model &amp; MCP Interface  <em>(In progress)</em></h2>
<ul>
<li>[x] Submit/complete URB pairing (<code>UrbTransaction</code>; unmatched submissions/completions flagged, not dropped)</li>
<li>[x] MCP server bootstrap + Claude Code connection over stdio (<code>bsu-tool mcp</code>)</li>
<li>[x] <code>list_devices</code> MCP tool (bus/device numbers, endpoints; paginated)</li>
<li>[x] Device identification from descriptors (vendor/product IDs, manufacturer/product strings)</li>
<li>[x] Core session model — <code>CaptureSession</code>, <code>USBDevice</code>, <code>USBEndpoint</code>, <code>Marker</code></li>
<li>[ ] URB decoder — Interrupt transfers (Isochronous remains out of scope)</li>
<li>[ ] <strong>pcap-ng writer module</strong> — counterpart to the reader</li>
<li>[ ] <code>load_capture</code> MCP tool — load a capture, return metadata, persist session state <em>(decode pipeline exists internally; exposing it as a tool is the remaining step)</em></li>
<li>[ ] <code>get_packets</code> MCP tool — decoded URBs filtered by device/endpoint, paginated</li>
<li>[ ] Named-marker MCP tools — <code>mark_session_marker</code>, <code>list_session_markers</code></li>
<li>[ ] Retrieve packets between two named markers</li>
<li>[ ] Session model build-out — decoded-packet storage + device/endpoint &amp; marker lookups</li>
<li>[ ] Session model build-out — capture-session summary + marker validation</li>
<li>[ ] Unify the session model across CLI and MCP + JSON-friendly (de)serialization</li>
<li>[ ] AI-driven session — Claude Code enumerates devices, retrieves packets, and summarizes a capture with no human input after start</li>
<li>[ ] Ground-truth validation report — documented Claude Code analysis of ≥2 provided reference devices</li>
</ul>
<hr>
<h2>Milestone 3 — Protocol Analysis  <em>(Upcoming)</em></h2>
<ul>
<li>[ ] Repeated URB sequence detection</li>
<li>[ ] Command/response pairing — semantic (match a command URB to its response, possibly across endpoints)</li>
<li>[ ] Protocol-hypothesis MCP tool — produce a structured, human-readable protocol description from a capture</li>
<li>[ ] End-to-end demonstration — load a capture, run a Claude Code analysis session, and produce a protocol description good enough to write a driver from; recorded and reproducible</li>
<li>[ ] Extended ground-truth validation across ≥2 provided devices</li>
</ul>
<hr>
<h2>Milestone 4 — Polish, Documentation &amp; Delivery  <em>(Upcoming)</em></h2>
<ul>
<li>[ ] Resolve all known defects from M1–M3, or document them as known limitations</li>
<li>[ ] Complete user guide — installation, basic usage, and ≥2 worked examples with provided reference devices</li>
<li>[ ] API reference documentation generated from doc comments</li>
<li>[ ] Test suite covering all core decoding paths, green in CI <em>(suite + CI already in place; M4 extends coverage)</em></li>
<li>[ ] Installation verified from scratch on stock Debian 12 / Ubuntu 24.04 — by a team member other than the installer's author</li>
<li>[ ] Public release state — repository public, LICENSE file in repo root, <code>CONTRIBUTING.md</code> <em>(dual license already declared)</em></li>
</ul>
<hr>
<h2>Stretch Goals (from the proposal)  <em>(Optional — not required for basic completion)</em></h2>
<ul>
<li>[ ] Skeleton code generation — emit compilable Rust or Python that communicates with an analyzed device, from a protocol hypothesis</li>
<li>[ ] Windows live-capture support via USBPcap — analyze devices without an existing Linux driver</li>
</ul>
</body></html><!--EndFragment-->
</body>
</html>