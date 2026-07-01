# Sponsor Communication Log

## Purpose

_**This log is maintained as part of our commitment to transparent open source development. All entries are summaries and do not contain private or sensitive information.**_

Every significant interaction with Bart is logged here so the full team stays informed and we have a record. This also serves as evidence for our mid-project presentation that we have been actively engaging our sponsor.

---

## April 9 2026 — Initial Email
**Medium:** Email

**From:** Ariella Marchuk

**To:** Bart Massey (bart@cs.pdx.edu)

**Summary:** Introduced team, expressed interest in bsu-tool before Research Week. Mentioned interest in improving UX for security researchers and open source driver developers, and plans to reach out to researchers in the space during Research Week.

**Outcome:** Bart responded quickly and scheduled a call for the next day and shared his cell.

---

## April 10 2026 — Phone Call
**Medium:** Phone call, approximately 30 minutes

**Participants:** Ariella Marchuk and Bart Massey

**Summary:** Discussed project history including the 2017 capstone attempt, confirmed Python as our language choice, discussed AI usage expectations, project management advice including slack time and daily standups, and asked about researcher contacts in the USB driver space.

**Key decisions made:** Python confirmed, AI usage non-negotiable, transparency required, daily standups recommended, slack time built into all estimates.

**Outcome:** Building of rapport established.

---

## April 10 2026 — Follow Up Email
**Medium:** Email

**From:** Ariella Marchuk

**To:** Bart Massey

**Summary:** Confirmed Python decision, mentioned that a team member had already flagged GitHub Actions for automated PR testing, asked about existing reference captures and researcher contacts in the USB driver development space.

**Outcome:** Bart replied with the following key information:

- We need to capture USB traffic ourselves using Wireshark and learn how to do it, not rely on existing captures
- Introduced two additional contacts for our researcher outreach:
  - **Prof Wu-Chang Feng** — Professor, co-sponsor on the project
  - **Prof Kevin McGrath** — Additional contact in the USB driver development space
- Confirmed the GitHub Actions comment was a good sign and the team was on the right track

---

## April 22 2026 — Project Assignment Email
**Medium:** Email

**From:** Bruce Irvin (PSU Capstone Coordinator)

**To:** Ariella Marchuk and Bart Massey (CCd)

**Summary:** Official notification that Team Ariella has been assigned to the BSU-tool project. Bruce introduced Ariella as team lead to Bart and requested that we arrange a kickoff meeting.

**Bart's response:** Replied promptly expressing excitement to work with the team and suggesting we plan a meeting for early the following week.

---

## April 24-25 2026 — Meeting Scheduling
**Medium:** Email

**Participants:** Ariella Marchuk and Bart Massey

**Summary:** Coordinated timing for the kickoff meeting. Agreed on Tuesday April 28 at 4pm during the regular Capstone class time slot. Bart confirmed he preferred Zoom or Discord video for the first meeting to see the team.

**Additional notes from Bart in this exchange:**
- Confirmed Discord is fine for team internal use but he prefers not to be on it
- Requested a Signal group chat as his primary async communication channel
- Asked us to contact Elisa Salgado regarding purchasing and Claude account funding

---

## April 28 2026 — Kickoff Meeting
**Medium:** Zoom, approximately 30 minutes

**Participants:** Full team (Ariella Marchuk, Alicia Curths, Trevor Thompson, Michael Bell, Dylan Mills, Andrew Ho, Jiehe Chen) and Bart Massey

**Summary:** First time full team met Bart. Covered project expectations, sponsor role, AI usage, stretch goals, USB device research, Signal chat setup, repo review, and communication norms. Bart praised Trevor's repo setup specifically.

**Key points from Bart:**
- He will not proactively manage the project. Ask him things and he will answer. We drive everything.
- If the tool does not end up being great at USB reverse engineering that is an acceptable outcome. Building the tool is the deliverable.
- Stretch goals are officially off the table. Plan without them.
- USB 2.0 only. Full speed and high speed. Not USB 3.0 super speed.
- Use Claude for everything including project planning and scheduling, not just coding.
- Never ghost him. Always be honest about where we are even if it is bad.
- Signal group chat is the best way to reach him outside of meetings.
- Put everything in the repo including designs and requirements, not just code.
**Outcome:** Signal group set up. Team fully introduced. Bart happy with repo state. Follow up meeting to be scheduled for week after Paris trip.

---

## May 5 2026 — Claude Accounts Procurement
**Medium:** Email

**Participants:** Ariella Marchuk, Elisa Salgado (PSU purchasing), Bart Massey (CC)

**Summary:** Ariella emailed Elisa Salgado per Bart's instruction to arrange Claude account purchases for the team. Requested Claude Max 5x for Ariella and one other team member, Claude Pro for remaining five members (~$300/month total). Bart CC'd.

**Key decisions made:** Account tier selection confirmed: Max 5x for TL and primary developer, Pro for rest of team.

**Outcome:** Awaiting confirmation from PSU purchasing.

---

## May 11 2026 — Device Selection and Architecture Questions
**Medium:** Text message + Email

**Participants:** Ariella Marchuk, Bart Massey, Wu-Chang Feng

**Summary:** 
- Ariella texted Bart two questions: (1) capture workflow — should tshark be wrapped inside MCP tools or run manually by the user, and (2) Goodix fingerprint reader proposed as primary test device by Alicia Curths. 
- Bart replied confirming the fingerprint reader is acceptable provided no secret key extraction, and that the eventual tool should wrap captures via MCP but starting with manual tshark captures is fine for now. 
- Ariella followed up with a full email to both Bart and Wu-Chang attaching Alicia's privacy and sanitization analysis document.

**Key decisions made:** 
- Capture workflow confirmed — tshark wrapped inside MCP tools is the target architecture. 
- Manual tshark captures acceptable for Milestone 1. 
- Goodix fingerprint reader approved as test device subject to sanitization plan.

**Outcome:** 

Meeting scheduled for May 12 2026 at 1600 via Zoom with Bart and Wu-Chang. Wu-Chang confirmed as co-sponsor with focus on MCP server construction and deployment.

---

  ## June 4 2026 — Pre-Mid-Project Call
  **Medium:** video call

  **Participants:** Ariella & Bart 

  **Summary:** WIP review one week before the mid-project meeting. Bart said the team is well on its
  way. Key guidance: isochronous out of scope everywhere; descriptors + device negotiation must be
  captured/decoded (crucial for the AI); don't reflexively exclude HID (scope line = vendor-specific
  behavior); adopt a V-model with locked tests; git discipline (Claude never pushes, commit only when
  asked, no amend); dev + feature branch model; weekly summer meetings. Reiterated "ChaosKey" as
  target device. Noted the pcap-ng writer is a different style than he expected.

  **Key decisions made:** See the June 4 2026 entries in the Decisions Log.

  **Outcome:** Direction confirmed for Term 2; open items to resolve, file-vs-live capture story, HID
  scope, descriptor milestone, ChaosKey as a second reference device.


---


## Template for Future Entries

**Date:**

**Medium:**

**Participants:**

**Summary:**

**Key decisions made:**

**Outcome:**
