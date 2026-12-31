---
name: pending-items-chaser
description: Scan sent items and open tasks to find everything still waiting on a contact, organization, or third party, group by urgency, and draft thread-matched follow-ups. Use for a pending-items sweep. Nothing is sent without explicit human approval. Identifiers truncated to last 4 characters/digits.
---

# Pending Items Chaser

## Purpose
Find open, waiting items once, group them by urgency, and prepare — not send — follow-ups matched to the original thread.

## When to Use
- User asks what is still waiting on a contact or third party
- Periodic sweep of sent items + open tasks
- User wants drafts prepared for review

## Do Not Use For
- Creating a new first-contact message — use meeting-confirmer
- Confirming a new meeting — use meeting-confirmer
- Sending without a separate approval step

## Required Inputs
1. Sent items source (read-only) and open tasks source (read-only)
2. Urgency thresholds from settings, defaults if unset: 7+ days standard, 3+ days if source-flagged time-sensitive
3. Recipient verification rule / contact source

If sources, date range, or coordinator/owner is ambiguous, ask first.

## Guardrails
- Drafts only. Nothing is sent, closed, or changed in a system of record.
- Dedupe: one item found in both sent and tasks = one entry.
- Exclude completed, cancelled, and superseded items — list exclusions in count.
- Do not infer time-sensitive from tone. Use only an explicit flag in the source.
- Do not invent dates, amounts, or commitments. Identifiers show only last 4 characters/digits.
- Identity & context check: confirm running user and coordinator/owner.
- No credentials requested or stored.

## Instructions

1. **Verify context.** Confirm user, coordinator/owner, sources, and date range.

2. **Scan read-only.** Collect from sent items and open tasks separately. Record date sent / date opened, recipient, subject/thread ID, and time-sensitive flag as found.

3. **Filter and dedupe.** Remove completed/cancelled. Merge duplicates by thread + contact + subject. Keep earliest relevant date.

4. **Classify by urgency, using thresholds from settings:**
   - **Do now / 7+ days:** Waiting 7+ days, or 3+ days and flagged time-sensitive
   - **Recently sent:** Under threshold and not flagged
   - **Needs review:** Missing recipient, missing date, duplicate with conflicting status, or flag unclear
   State thresholds used in the output.

5. **Present counts first.** Total waiting, by urgency group, plus number excluded as completed/cancelled. If a group is empty, say so.

6. **Verify recipients.** For each draft candidate, confirm recipient name and contact method match the original thread. Flag mismatches as `Check` — do not draft to a guessed address.

7. **Draft thread-matched follow-ups.** Reply in the original thread/context if available. Reference only facts already sent. Keep a placeholder for any date/commitment the user must confirm: `[Confirm before sending]`.

8. **Approval gate.** Show grouped lists and draft examples. Ask: approve drafts for preparation, edit, or assign for manual follow-up? Wait for explicit reply. Send nothing.

## Example Input (Fictitious)

> Sweep sent items and open tasks for items waiting 7+ days, or 3+ days if flagged time-sensitive. Draft follow-ups, don't send anything.

Sample found: 3 items waiting 8 days, 1 time-sensitive waiting 4 days, 1 waiting 1 day, 2 completed.

## Example Output Template

**Thresholds used:** 7+ days standard / 3+ days time-sensitive (from settings)
**Counts:** Waiting: [ ] | Do now: [ ] | Recently sent: [ ] | Needs review: [ ] | Excluded completed/cancelled: [ ]

### Do Now — Drafts Prepared, Unsent
| Contact / Third Party | Waiting Since | Thread / Task | Draft Status |
|---|---|---|---|
| [Name] — ref `...1234` | [Date as found] | [Thread/ID] | Draft ready / Check recipient |

### Recently Sent
- [Summary only, no draft needed yet]

### Needs Review
- [Item and what is missing/unclear]

### Draft Template (Unsent, Thread-Matched)
Subject: Re: [Original subject]

Hi [First name],

Following up on [one factual reference from the original thread only].

[Confirm before sending — do not invent a new date or amount.]

Best regards,
[Coordinator name as approved]

**Next step:** Approve drafts, edit, or reassign. Nothing sent.

Version: 1.0 (personal)   