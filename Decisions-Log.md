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

## Template for Future Entries

**Date:**

**Decision:**

**Reasoning:**

**Implications:**