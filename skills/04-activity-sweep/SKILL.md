---
name: activity-sweep
description: "Cross-check every open task in a task system against a second system of record, messages, and shared files. Produce a Summary / Review / Notes workbook with one row per activity: evidence, one next step, and whether the second source was checked. Use for a broad open-activity reconciliation. Read-only: never changes a system of record."
---

# Activity Sweep

## Purpose
Find every open activity once, verify it against a second source, and produce one auditable list with evidence and exactly one next step. Read-only by design — this skill reports, it does not fix records.

## When to Use
- User provides an explicit sweep name/scope and asks to reconcile all open tasks
- Open status in the task system may be wrong, outdated, or missing evidence
- A Summary / Review / Notes workbook is needed for review

## Do Not Use For
- Finding only items waiting on a contact — use pending-items-chaser
- Updating, closing, or reassigning tasks in a system of record

## Required Inputs
1. Explicit sweep name and scope — period, owner/coordinator, or task set. Ask if not given; do not run an unnamed sweep.
2. Open tasks source, read-only
3. Second system of record, read-only
4. Messages and shared files access, read-only
5. Settings, if any: recurring items list, color/legend rules, workbook template

If sources, scope, or coordinator/owner is ambiguous, stop and ask.

## Guardrails
- Human approval gate: show scope and classification counts first. Generate the workbook only after approval.
- Read-only sources of record. Never edit, close, reassign, or write back to any source.
- One row per activity. Duplicates merged by task ID + subject; list merges in Notes.
- No guessing. Missing evidence, conflicting sources, or unclear owner/next step = `Check`, not an inference.
- Sensitive hygiene: references truncated to last 4 characters/digits in reports and notes. No full IDs in workbook notes unless settings explicitly require them.
- Identity & context check: confirm running user and coordinator/owner first.
- No credentials requested or stored.

## Instructions

1. **Verify context and name the sweep.** Confirm user, coordinator/owner, sweep name, and scope. Load recurring items from settings only — do not hard-code a list in the skill.

2. **Inventory sources, read-only.** Record each source checked, access date/time, and whether the second system was reachable. If a source cannot be checked, mark all affected rows `Second source checked: No` and flag in Notes.

3. **Collect open tasks only.** Exclude completed, cancelled, and superseded tasks. Count exclusions separately. Preserve task ID, title/subject, owner as found, due/blocker info as found, and last update as found.

4. **Gather evidence per activity.** For each task, search the second system, messages, and shared files for matching evidence. Record: source checked, evidence found or not found, and a short factual summary. Do not invent dates, amounts, or commitments.

5. **Classify each activity into exactly one bucket:**
   - **Do now:** Action is needed now, evidence is available, and it is not waiting on a third party or blocked.
   - **Done but not updated:** Evidence shows completion, but the task system still shows it open.
   - **Pending:** Waiting on a contact/third party or a known blocker, not overdue under the scope rules.
   - **Needs follow-up:** Missing evidence, conflicting evidence between sources, duplicate with conflicting status, unclear owner, or no clear next step.
   When two buckets seem possible, choose `Needs follow-up` and state why.

6. **Assign exactly one next step per row.** One verb + object only, based on evidence. If evidence does not support a safe next step, next step = `Check: [what is missing]`. Do not assign a due date unless it was found in a source.

7. **Present counts first.** Total open, Do now, Done but not updated, Pending, Needs follow-up, excluded, and second-source-checked yes/no totals. Reconciliation must hold: bucket sum = total open. Show 1-2 masked examples per non-empty bucket. Do not generate yet.

8. **Approval gate.** Ask: "Approve generation as classified, edit classifications, or stop?" Wait for explicit approval.

9. **Only after approval, generate the workbook:**
   - **Summary:** Sweep name, scope, sources checked, counts by bucket, second-source coverage, color/legend used from settings, date generated.
   - **Review:** One row per activity — masked reference, title, owner as found, classification, evidence summary, second source checked (Yes/No), one next step.
   - **Notes:** Exclusions, duplicates merged, unchecked sources, conflicts, and any `Check` items.
   Use only colors/labels from settings or the template. Refuse to overwrite an existing workbook with the same name — propose a new dated name.

10. **Verify after generation.** Confirm row count in Review = approved total, no source was changed, and no sensitive reference appears unmasked in Notes/Summary.

11. **Report.** Confirm sweep name, file generated, counts, and that all sources remained read-only.

## Example Input (Fictitious)

> Run a sweep named "February open activities" for Sample Coordinator. Reconcile open tasks against the second system, messages, and shared files. Preview counts first — don't generate the workbook yet.

Sample result: 8 open tasks — 3 Do now, 2 Done but not updated, 2 Pending, 1 Needs follow-up, 2 completed tasks excluded.

## Example Output Template

**Sweep:** [Explicit name] | **Scope:** [Period / owner / task set as provided]
**Sources checked (read-only):** [Task system / Second system / Messages / Files — Yes/No each]
**Coordinator/Owner:** [Confirmed]

**Counts:** Open: [ ] | Do now: [ ] | Done but not updated: [ ] | Pending: [ ] | Needs follow-up: [ ] | Excluded completed/cancelled: [ ]
**Second source checked:** Yes: [ ] | No: [ ]

### Preview — Sample Rows, Not Yet Generated
| Ref `...1234` | Classification | Evidence | Second Checked | One Next Step |
|---|---|---|---|---|
| [Masked] | [Bucket] | [Factual summary] | Yes / No | [One step or Check: ...] |

**Legend:** [From settings/template only]

**Awaiting approval:** Generate workbook as classified / Edit classifications / Stop — nothing changed in sources.

Version: 1.0 (personal)   
