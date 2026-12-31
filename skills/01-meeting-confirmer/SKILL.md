---
name: meeting-confirmer
description: Build a calendar invite and confirmation message for a booked meeting, or a first-contact scheduling message for a new inquiry, after a full-length conflict check including buffers. Use when the user asks to confirm or book a meeting. Waits for explicit approval before creating an event or sending a message.
---

# Meeting Confirmer

## Purpose
Prepare — not execute — a meeting confirmation for two cases: (A) an already-agreed meeting needing an invite + confirmation, or (B) a new inquiry needing a first-contact message with a scheduling link. Check the full proposed duration plus buffers first, show drafts, and wait for explicit approval.

## When to Use
- User provides contact, purpose, date/time, and duration for a meeting to confirm
- User receives a new inquiry and wants a first-contact scheduling reply drafted
- User asks to check availability before booking

## Do Not Use For
- Booking multiple meetings from a list in one pass — confirm one at a time
- Sending without approval

## Required Inputs
- Contact name and contact method
- Case type: A) booked confirmation or B) new inquiry
- For A: date, start time, duration, location/video link, attendee details
- For B: scheduling link from user settings only
- Buffer rule from settings, if defined

If any required item is missing, ask. Do not invent a time, duration, location, or link.

## Guardrails
- Human approval gate: no event is created and no message is sent until the user explicitly approves the exact draft shown.
- Conflict check covers the entire proposed duration, plus the buffer before and after from settings. If no buffer is set, state that and ask — do not assume one.
- Read-only check first. Creation is a separate, approved step.
- Drafts are the default state.
- Do not include sensitive identifiers beyond what is needed for the invite. Truncate references to last 4 characters/digits.
- No credentials requested or stored.

## Instructions

1. **Verify context.** Confirm the running user and coordinator/owner. Ask if ambiguous.

2. **Determine the case.**
   - **Case A — Booked:** Proceed to step 3.
   - **Case B — New inquiry:** Do not create an event. Go to step 5 to draft a first-contact message with only the scheduling link provided in settings. If no link is in settings, ask the user for it.

3. **Gather and confirm details (Case A).** List date, start, duration, end time calculated from those inputs, attendees, purpose, and location/link. Flag any missing field as a question. Do not guess.

4. **Full-length conflict check.** Check all calendars in scope from start-minus-buffer through end-plus-buffer. Outcomes:
   - **No conflict:** Proceed to step 5.
   - **Conflict or possible conflict:** Show the conflicting item(s) exactly as found, with times. Offer alternatives only if the user asked for them. Do not book. Return to step 3 with a revised proposal.
   - **Cannot check:** State why (no access, ambiguous calendar). Do not proceed until resolved.

5. **Build drafts and show both.**
   - Case A: Draft calendar invite + draft confirmation message.
   - Case B: Draft first-contact message with scheduling link only.
   Show full text. No silent edits after approval is requested.

6. **Approval gate.** Ask for an explicit approval, e.g.: "Approve to create the event and send the confirmation, edit first, or cancel?" Wait for a clear yes to the shown version.

7. **Only after approval:** Case A — create the event, then send the confirmation as approved. Case B — send only the first-contact message. Verify both completed and report event/message status, with no extra actions taken.

## Example Input (Fictitious)

> Confirm a 60-minute introductory meeting with Jane Example (jane@example.com) on 2025-02-10 at 10:00, video call, coordinator is John Coordinator. Buffer rule is in settings. Show me drafts first.

## Example Output Template

**Case:** A — Booked confirmation / B — New inquiry
**Contact:** [Name, as provided]
**Proposed:** [Date, start, duration, calculated end]
**Buffer applied:** [From settings, or "Not set — confirmation needed"]

**Conflict Check:** [No conflict for full duration + buffers / Conflict: ... / Unable to check: ...]

### Draft Invite
- Title: [Generic title]
- When: [As proposed only]
- Where: [As provided only]
- Attendees: [As provided only]
- Notes: [Purpose, no sensitive data]

### Draft Message (Unsent)
Subject: [Confirmation / First contact]

Hi [First name],

[Case A: Confirm the date/time shown above.] [Case B: A scheduling link is below — no date is booked yet.]

[Scheduling link — Case B only, from settings]

Please let me know if you need to change anything.

Best regards,
[Coordinator name as approved]

**Awaiting approval:** Create and send as shown / Edit / Cancel — nothing done yet.

Version: 1.0 (personal)   