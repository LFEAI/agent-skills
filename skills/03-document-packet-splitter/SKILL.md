---
name: document-packet-splitter
description: Split one combined scanned PDF into one dated PDF per contact by detecting packet boundaries from letterhead, signatures, enclosures, and blank pages, then matching each packet by full name + address. Use when the user provides one combined scan with multiple signed packets. Every content page is assigned exactly once. Human approval required before splitting or saving.
---

# Document Packet Splitter

## Purpose
Split a single combined scan into separate, verified files — one per contact — without losing, duplicating, or misassigning a page, and without guessing a match.

## When to Use
- One PDF contains multiple signed letters/documents for different contacts
- Packet boundaries must be inferred from visual/page cues, not file names
- Output is one dated file per contact

## Do Not Use For
- Filing a single, already-separate signed document — no split needed
- Generating a new letter — no generation in this skill
- Splitting a single-contact document — no split needed

## Required Inputs
1. Source combined PDF, read-only. Record total page count.
2. Contact lookup source, read-only — full name + address
3. Output folder rule and file-naming rule from settings, including date format
4. Handling for the original source: keep by default

If source, lookup, destination, or naming rule is ambiguous, stop and ask.

## Guardrails
- Human approval gate: show the proposed packet map and matches first. No split/save until explicit approval.
- Read-only source. Never edit, rename, or delete the original unless separately approved.
- Exactly-once rule: content pages = packet pages + explicitly listed blank/unassigned pages. Total must reconcile to source page count.
- Match requires full name + address when both are present. Name-only = Possible Match.
- Refuse to overwrite an existing output file. Propose rename/archive instead.
- Sensitive hygiene: addresses and identifiers only where needed for matching/output names. Truncate references to last 4 characters/digits in chat reports.
- Identity & context check: confirm running user and coordinator/owner first.
- No credentials requested or stored.

## Instructions

1. **Verify context.** Confirm user, coordinator/owner, and that this is a combined multi-contact scan.

2. **Inventory the source, read-only.** Record total page count, file name, and source location. Note pages that appear blank, out of order, or unreadable.

3. **Build a proposed packet map.** For each page, classify using visual cues only:
   - Start cue: new letterhead, new greeting/name block, or a clear new-document header
   - Content: body, signature page, enclosures listed on the letter
   - End cue: signature block completed, enclosure set complete, or blank separator page before next start cue
   Produce a draft map: Packet A = pages X-Y, Packet B = pages X-Y, etc., plus a list of blank/unassigned pages. Do not split yet.

4. **Reconcile the map before matching.** Sum: packet pages + blank pages + unassigned pages. Must equal source total. Flag any unassigned *content* page as `Check` — do not force it into a packet.

5. **Match each packet.** Extract name and address from the packet itself, then check the read-only lookup:
   - Confident Match: name + address agree
   - Possible Match: name matches but address missing/different, similar names exist, or identity details are incomplete
   - No Match: no lookup entry for name + address
   - Duplicate: two packets appear to be for the same contact — list both ranges, do not merge automatically
   Never match on first name, email, or truncated reference alone.

6. **Preview outputs.** Show for each packet: proposed pages, match outcome, evidence, proposed file name and destination from settings, and collision check. State clearly: original will be kept, no overwrite.

7. **Approval gate.** Ask: "Approve split as mapped, edit map/matches, or stop?" Wait for explicit approval of the exact map.

8. **Only after approval:** Split by the approved ranges, one output per confidently matched contact. Possible/No Match packets are saved separately as `Needs Check` only if approved — otherwise hold them un-split.

9. **Verify after saving.** For each output, confirm page count matches its approved range and first/last page belong to that contact. Refuse to overwrite; if a collision was missed, stop and report it.

10. **Report.** List saved files with page counts, held/check packets, blank pages handled, and confirm total reconciliation and that the original is unchanged.

## Example Input (Fictitious)

> This one scan has signed letters for several contacts. Split it into one dated PDF per contact using name + address. Preview the packet map first — don't save anything yet.

Sample source: 12 pages total. Proposed: Packet A pages 1-3, Packet B pages 4-7, blank page 8, Packet C pages 9-12. Lookup: A matches name + address; B matches name only; C no match.

## Example Output Template

**Source:** [File name] | **Total pages:** [ ] | **Coordinator/Owner:** [Confirmed]

**Proposed Packet Map (Preview Only)**
| Packet | Pages | Match Outcome | Evidence |
|---|---|---|---|
| A | [X-Y] | Confident / Possible / No Match | Name + address as found |
| B | [X-Y] | [Outcome] | [Why uncertain, if any] |
| Blank / Unassigned | [Pages] | — | [Blank / Check reason] |

**Reconciliation:** Packet pages [ ] + Blank [ ] + Unassigned [ ] = Total [ ] — Matches / Does not match

**Proposed Outputs:** [File name -> Destination from settings] — No overwrite

**Awaiting approval:** Split as mapped / Edit map or matches / Stop — nothing saved yet.

Version: 1.0 (personal)   