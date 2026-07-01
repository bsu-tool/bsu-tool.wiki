# Decisions Log

## Purpose

Every major decision the team makes is recorded here with the date and reasoning. This keeps everyone aligned, gives Bart visibility into our thinking, and gives future teams context on why things are the way they are.

This log is maintained as part of our commitment to transparent open source development. All entries are summaries and do not contain private or sensitive information.

---

## April 9 2026 — Language Choice: Python

**Decision:** We will use Python, not Rust.

**Reasoning:** Team has Python experience across the board. Only one member has Rust experience. Bart confirmed on our April 10 call that Python is the right call given our experience distribution. Everyone needs to be able to read and understand the code, not just the person who wrote it. With only one Rust developer it would be too constraining even with AI writing most of the code.

**Non-negotiables that come with this decision:**

- All code must be fully type annotated throughout
- Must pass pyright strict with no errors on every PR
- ruff handles linting and formatting, no warnings allowed on any PR
- All public functions must have docstrings

---

## April 10 2026 — Repo Structure and Tooling

**Decision:** Adopt Trevor Thompson's GitHub repo template as our project foundation.

**Reasoning:** Trevor built a professional repo during Research Week that already implements all of Bart's non-negotiables from the proposal. Reviewed by team lead and confirmed appropriate. Bart specifically praised it at the kickoff meeting saying "you guys are way ahead of me."

**What is included:**

- Branch protection on main, cannot push directly
- PR description templates
- Python file formatting on commit using ruff
- Ruff lint checking on every PR
- Pyright strict type checking on every PR
- Blanket annotation checking, every function must have full type annotations
- Docstring checking, every public function must have a docstring
- PRs must pass automated testing
- Team member sign off required before merging
- Squash merging enforced
- MIT and Apache 2.0 dual license
- README with full setup instructions
- CONTRIBUTING.md with team workflow guide
- CLAUDE.md with full proposal for Claude Code context
- GitHub Actions CI
- Discord to GitHub integration for PR and commit notifications

---

## April 22 2026 — GitHub Organization

**Decision:** Host the project under the bsu-tool GitHub organization rather than a personal account.

**Reasoning:** Keeps the project independent of any individual team member's personal GitHub. Allows clean transfer of ownership after the capstone ends. Aligns with Bart's expectation that this becomes a real open source project that outlives our involvement.

**Organization:** https://github.com/bsu-tool

---

## April 28 2026 — Stretch Goals Removed from Planning

**Decision:** Do not plan for any stretch goals. Build a plan without them and with significant slack time.

**Reasoning:** Bart explicitly said at the kickoff meeting to work out a plan without stretch goals. His exact words were roughly "work out a plan early that doesn't include them and has plenty of slack time, and if we get to them we get to them." The project is hard enough without them.

**Stretch goals that are off the table:**

- Skeleton code generation
- Windows live capture backend via USBPcap

**Note:** Bart also mentioned he is now leaning toward running Windows software in a VM and capturing the packet stream coming from the VM rather than trying to run USB capture software natively on Windows. This changes the nature of the Windows stretch goal entirely.

---

## April 28 2026 — Sponsor Communication Channel

**Decision:** Signal group chat for Bart communication. Discord stays internal team only.

**Reasoning:** Bart requested Signal at the kickoff meeting. He follows it closely and it is his preferred async communication channel. Keeping Discord internal gives the team space to communicate candidly without sponsor pressure.

**Contact protocol:**

- Routine questions and updates: Signal group
- Urgent matters: text or call Bart directly
- Formal documentation and longer form communication: email
- Scheduled meetings: in-person or remotely over a call

---

## April 28 2026 — USB Scope: USB 2.0 Only

**Decision:** Target USB 2.0 devices only. Full speed and high speed. Not USB 3.0 super speed. Not USB On The Go.

**Reasoning:** Bart clarified this at the kickoff meeting. We are looking for old school devices that run USB 2.0, probably a lot of them in full speed mode and a few in high speed. Super speed is out of scope and adds complexity with no benefit to our core use case.

---

## April 28 2026 — AI Usage: Required Throughout

**Decision:** Claude and Claude Code are required tools for this project, not optional supplements. AI usage must be documented at each milestone check-in.

**Reasoning:** Bart was explicit at the kickoff meeting that this project probably cannot be completed without AI assistance. AI is to be used for everything including project planning, scheduling, requirements analysis, architecture design, code writing and review, and USB protocol learning. This is not a shortcut, it is the intended workflow.

**Documentation requirement:** At each milestone check-in we must describe how AI tools were used, what worked, and what did not. This is a deliverable not an afterthought.

---

## May 5 2026 — Capture Workflow: MCP-Wrapped tshark

**Decision**: The target architecture wraps the capture process inside MCP tools so Claude controls capture start, stop, and device identification. tshark remains the underlying capture tool.

**Reasoning**: Trevor proposed this approach with a detailed architecture diagram. Alicia confirmed it is technically feasible. Bart confirmed on May 11 via text: "the eventual tool should run its own captures via MCP, but starting with tshark captures to get things going makes sense." The proposal language also supports this reading: "the analyst's only required physical intervention is operating the device during capture."

**Implications**: MCP tools will include get_bus, start_cap, add_marker, stop_cap, and compile_data. The analyst physically operates the device but does not need to run terminal commands. Manual tshark captures are acceptable for Milestone 1 while the MCP capture wrapper is being built.

---

## May 5 2026 — pcap-ng Architecture: Internal Layering

**Decision**: pcap-ng parsing is kept internal to bsu_tool.pcapng and is not exposed directly to MCP. Only the URB decoder layer is public-facing.

**Reasoning**: Proposed by Alicia Curths with architecture diagram. Fewer MCP integration points makes the interface cleaner and easier to test independently. The URB decoder receives a path to a .pcapng file, uses the pcapng module internally to parse blocks, extracts decoded URB data, and hands that to MCP. The pcapng layer and URB layer can be tested independently.

**Implications**: bsu_tool.pcapng is an internal implementation detail. External code should import from bsu_tool.urb, not bsu_tool.pcapng directly.

---

## May 11 2026 — Primary Test Device: Goodix Fingerprint Reader

**Decision**: The Goodix fingerprint reader (USB ID 27c6:63ac, built into Alicia Curths' Dell laptop) is approved as a primary test device subject to the sanitization plan documented by Alicia.

**Reasoning**: Device has a fully vendor-specific protocol (bInterfaceClass = 255), one interface, two bulk endpoints, and an open source Linux driver (libfprint/goodixmoc) available for ground-truth validation. Bart approved on May 11 with the condition that no secret key extraction is involved. Alicia's privacy analysis confirmed captures contain no raw fingerprint images. only abstracted template data and user identifiers which will be sanitized before committing to the public repo.

**Implications**: Raw enrollment captures are private and never committed to the repo. Public test fixtures will be sanitized using a utility written as part of the decoder work. Wu-Chang Feng will review the sanitization plan given his security background.

---

## May 11 2026 — Co-Sponsor: Wu-Chang Feng

**Decision**: Wu-Chang Feng (PSU CS) confirmed as co-sponsor with focus on MCP server construction, hosting, and deployment.

**Reasoning**: Bart suggested Wu-Chang as co-sponsor. Wu-Chang confirmed via email on May 7 that he is happy to be involved. His specific focus is implementation and deployment issues related to MCP server construction and hosting.

**Implications**: Wu-Chang joins Bart as a point of contact for MCP architecture questions. First team meeting with Wu-Chang scheduled for May 12 2026 at 1600.


---

  ## June 2 2026 — Architecture Approved + Term 2 Scope (Wu-Chang Feng)

  **Decision:** Wu-Chang approved the architecture as drawn ("I actually think this is the right
  architectural approach"). Term 2 adds three process/scope items on top of the MCP tools: a Skills
  layer, token-frugal tool design, and spec-first development. A Karpathy-style knowledge wiki is
  tracked as an optional stretch.

  **Reasoning:** Skills encode reusable USB-analysis workflows on top of the tools; token-frugal
  design reduces cost and hallucination; spec-first ("measure many times, cut once") reduces rework.
  Positioned for the capstone/job market as "harness engineering."

  **Implications:** One small skill per team member (built once the underlying tools exist). Tools
  return the minimum a skill needs. Detailed spec precedes any Claude Code build work.

---

  ## June 4 2026 — Pre-Mid-Project Sponsor Guidance (Bart Massey)

  **Decision(s):**
  - Isochronous transfers are out of scope and needs to be stated in every doc
  - Decoding USB descriptors (device / config / endpoint) and the initial device
    negotiation/enumeration is a **committed feature** and is crucial input for the
    AI's analysis.
  - Do not reflexively exclude HID / standard classes since the real scope line is vendor-specific
    *behavior*, not the device-class label.
  - **Git policy:** Claude commits only when explicitly asked, in scoped, non-amended commits, with
    the ask-before-commit hook ON; a human pushes to upstream. Advised in this meeting to never let Claude push.
  - **Process = V-model:** humans write the spec + high-level architecture; Claude checks the spec and
    does detailed design. Lock spec-derived acceptance tests and design-derived unit tests (Claude
    must ask before changing a test). No one-shot coding; module-by-module.
  - Branch model: adopt a dev branch + feature branches; keep git history clean; prune merged branches.
  - Meetings: once weekly during the summer, whoever is useful.

  **Reasoning:** Interrupt transfers aren't necessarily periodic; descriptors are hard but essential;
  Claude is weak at requirements/spec/architecture but decent at detailed design, so lock the tests
  and force explicit negotiation on any test change.

  **Implications:** New backlog ticket for descriptor/enumeration decoding (high-prio). Docs must tell
  one consistent "built now (file-based) vs planned (MCP-wrapped tshark live capture)" story. 


---

## Template for Future Entries

**Date:**

**Decision:**

**Reasoning:**

**Implications:**