# Kickoff Meeting with Bart Massey
Date: April 28 2026

Attendees: Full team plus Bart Massey

Format: Zoom

## Key Points from Bart
* The project is ours to run. 
* Bart will help when asked but will not proactively manage or direct the work. We ask, he answers.
* If we build the tool and it does not turn out to be great at USB reverse engineering that is an acceptable outcome. We are building the tool. Whether the tool works perfectly is on Bart as the customer.
* Stretch goals are officially off the table. Plan without them. If we get to them great, if not that is fine.
* USB 2.0 only. Full speed and high speed. Not USB 3.0 super speed. Not USB On The Go.
* Use Claude for everything. Not just coding. Project planning, scheduling, specifications, design analysis. The only way this project gets done is with heavy AI assistance.
* Never ghost Bart. Always be honest about where we are even if it is bad. Put everything in the repo so he can see what is happening as it happens.
* Everyone should do a USB crash course. Device descriptors, USB device classes, bulk vs interrupt vs isochronous transfer modes.
* For USB device research - find Linux device drivers for weird hardware first then that tells you what hardware to buy.

---

# Pre mid-project meeting

**Date:** 2026-06-04 video call ·
**Present:** Ariella + Bart · **Purpose:** WIP review before mid-project.

---

## 1. Progress verdict — positive
- Bart believes we're **well on our way**. He liked what he saw ("this is good").

## 2. Scope decisions & clarifications
- **Isochronous: OUT of scope, say so *everywhere*.** (Audio/video, timing-constrained.) Make this
  consistent across every doc.
- **HID / standard device classes — don't reflexively exclude.** Bart pushed back on "no point
  looking outside vendor-specific classes." There's a lot of interesting RE left in **HID** devices.
  He's *not mandating* HID work, but the real scope line is **vendor-specific *behavior*, not the
  device-class label** — some HID devices have undocumented vendor behavior worth analyzing.
  → **Decision needed:** soften the blanket "HID out of scope" language in CLAUDE.md / docs.
- **Interrupt transfers aren't necessarily periodic** — they can be out-of-band; they don't have to
  exist on a given device. Correct the mental model in the decoder + docs (relevant to PARSE-03).
- **Target platform: Linux** (confirmed for now). **Windows live capture** still only floated
  (stretch / out).

## 3. New / emphasized requirement: descriptors + device negotiation 
This was the biggest concrete ask:
- We **must capture and decode USB descriptors** — **device, configuration, and endpoint
  descriptors** (Bart lumps these as "the device descriptor") — **and the initial device
  negotiation / enumeration**.
- The initial negotiation is a **crucial piece for the AI to look at** — it's how Claude learns what
  the device *is* before analyzing runtime traffic.
- Bart flagged this as a point of confusion to resolve: *how do we get device descriptors during the
  initial negotiation?* 
- → **Action:** elevate descriptor + enumeration decoding from an optional "Future" item to a
  **committed feature** (new ticket added to the sprint backlog).

## 4. Product framing — this is NOT clean-room RE
- The workflow is **context-rich, not blind**. We *offer Claude all known prior information* about
  the device — a thorough description of what it is, what it does, and what's already known — then
  ask it to analyze. Claude will also have to **ask the user to physically interact** with the
  device during capture.
- Design implication: the protocol-hypothesis flow (M3) should *ingest known device context*, not
  pretend ignorance. This is exactly what the (stretch) knowledge-wiki idea would feed.

## 5. Process guidance and Claude tips! — the V-model + how to actually use Claude (strong recommendation)
Bart was emphatic here. His model of Claude's strengths/weaknesses:
- **Bad at:** gathering requirements, writing specs, and **architecture**. Don't outsource these.
  → *You* write the spec by hand and set the **high-level architecture**; use Claude to **check**
  your spec, not author it.
- **Decent at:** **detailed design** (after you give it the high-level architecture) and coding
  module-by-module.
- **Don't one-shot code.** Give it a module, then the next module.

**The V-model he recommends:**
```
      spec ─────────────► acceptance tests (from the spec)      \        /
        │                         ▲                              \      /
   detailed design ──────► unit tests (from the design)           \    /   ← lock the tests
        │                         ▲                                \  /
       code  ──────────────────────                                 \/
```
- After the **spec**, derive **acceptance/black-box tests directly from it** → **lock them**:
  *"Claude, you can't touch these without asking me."*
- After **detailed design**, have Claude write **unit tests** → **lock them too.**
- Then Claude codes. On the way back "up" it'll discover issues and ask *"can I change this test?"* —
  **that's the point**: you argue about test changes **explicitly**, instead of Claude silently
  rewriting tests to make bad code pass.
- You don't have to read every line, but **watch it work** ("if you're doomscrolling, watch Claude
  instead"). Let it do the busy work.

## 6. Git discipline — sponsor policy (matches how we already work) 
- **Never let Claude push.** Bart *"would never let it push anything ever"* — a human pushes to
  upstream manually; Claude's judgment isn't good enough for that.
- **Commit only when the user asks**, and **keep the ask-before-commit hook ON** — turning it off
  "will garbage your record real bad."
- **No amending** — Claude tends to amend the current commit; tell it explicitly to make **separate,
  scoped commits** ("this commit does X, that one does Y — don't amend").
- **Be explicit** about commit boundaries; the more explicit, the better.
- **Do actually commit** though — don't hoard uncommitted work.
- **Branch model:** adopt a **dev branch + feature branches** (feature-per-piece-of-work helps with
  tagging); keep **git history clean** so we can see what happened later; **clean up branches.**
  (Matches the mid-project doc's stated intent to move to dev/feature/release branches.)

## 7. Ideas floated (exploratory — NOT commitments)
- **USB gadget / loopback simulator:** using USB-OTG, connect two ports on one Linux box and run a
  daemon that presents one port as a **USB gadget** to the other — to *simulate* a device and
  generate test traffic without physical vendor hardware. Bart hasn't seen anyone do it; a port can
  choose to be either end. **Needs USB-C hardware.** Interesting research/stretch angle.
- **~20 concurrent Claude agents** on sub-problems — people recommend it; "notorious." Exploratory.

## 8. Device candidates
- **"The chaos key"** — almost certainly **ChaosKey** (Bart & Keith Packard's open-source USB true
  random-number generator). A *good* target/example: it's vendor-ish, and being open-source gives us
  **ground truth**. *(confirm the device)* → add to wiki **USB-Device-Candidates**.

## 9. Notes on the writer module
- Bart said the **pcap-ng writer module is a different style than he expected.** 

---
