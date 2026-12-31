# Personal AI Agent Skills

> Four reusable agent skills for general coordination workflows — confirming meetings without conflicts, chasing pending items, splitting combined document packets, and sweeping open activities for gaps.

I design and maintain **agent skills** (structured `SKILL.md` instruction sets) that turn a large language model into a reliable, human-in-the-loop operations assistant. Each skill encodes a general workflow with explicit guardrails: **nothing is sent, overwritten, or guessed** without human approval.

This is a personal, independent project by LFEAI. It is not affiliated with, endorsed by, or connected to any employer, client, organization, or product. All examples use fictitious, sample data only.

## Why This Exists

Coordination work is full of repetitive, high-stakes steps: confirming a meeting without double-booking, finding items still waiting on someone else, splitting one combined scan into separate files without losing a page, and checking that no open activity was missed.

I built these skills to handle that work **deterministically** — the AI does the reading, matching, drafting, and cross-checking; a human approves every action with external consequences.

The result: routine follow-through can be driven with short natural-language commands, while the agent follows consistent, written rules for safety and accuracy.

## Workflow at a Glance

1. SCHEDULE Confirm a meeting with a full-length conflict check
2. FOLLOW UP Draft follow-ups for items waiting on someone else
3. FILE Split a combined packet into one verified file per contact
4. OVERSIGHT Sweep all open activities against a second source


Skills are used independently or in sequence, depending on the task. Every external action — create, send, save, delete — waits for explicit approval first.

## The Four Skills

| # | Skill | What It Does |
| :--- | :--- | :--- |
| 01 | [Meeting Confirmer](./skills/01-meeting-confirmer/) | Builds a calendar invite + confirmation message for a booked meeting, or a first-contact message with a scheduling link for a new inquiry. Runs a full-length conflict check, including scheduling buffers, and waits for explicit approval before creating the event. |
| 02 | [Pending Items Chaser](./skills/02-pending-items-chaser/) | Scans sent items and open tasks to find everything still waiting on a contact or third party. Groups items by urgency — 7+ days, 3+ if flagged time-sensitive, recently sent, needs review — and drafts thread-matched follow-ups. References show only the last four characters/digits. Nothing is sent. |
| 03 | [Document Packet Splitter](./skills/03-document-packet-splitter/) | Takes one combined scanned PDF, identifies where each packet starts and ends using letterhead, signatures, enclosures, and blank pages, matches each packet to a contact by full name + address, and saves one dated PDF per contact. Every content page is used exactly once. |
| 04 | [Activity Sweep](./skills/04-activity-sweep/) | Cross-checks every open task against a second system of record, messages, and shared files. Produces a spreadsheet (Summary / Review / Notes) with one row per activity: evidence, one next step, and whether the second source was checked. Sorted into *Do now*, *Done but not updated*, *Pending*, *Needs follow-up*. Read-only. |

## Design Principles

Every skill shares the same non-negotiables:

- **Human approval gate.** Any action with external effect — creating an event, sending a message, filing a document — waits for an explicit "yes." Drafts and previews are the default state.
- **Read-only sources of record.** Source databases and task systems are treated as read-only. The agent never writes back without a separate, approved step.
- **No overwrites, no guessing.** Filing steps preview before saving, refuse to overwrite, and mark unclear evidence as `Check` rather than inferring an answer.
- **Sensitive data hygiene.** IDs and other references never appear unnecessarily in messages, task notes, or reports. References are truncated to the last four characters/digits in previews.
- **Identity & context check.** Each skill verifies which user is running it and for which owner/coordinator before proceeding; if either is ambiguous, it asks.
- **No credentials requested.** The agent never asks for or stores a login or password.

## How the Skills Connect
   
meeting-confirmer ──► pending-items-chaser
(inquiry / meeting goes quiet)

document-packet-splitter (standalone, for combined scans)
activity-sweep (oversight, run on demand)


The human starts each independent skill. Within a skill, decision branches have explicit outcomes — there are no hidden automatic sends or saves.

## Architecture

Each skill is a self-contained folder following the [Agent Skills](https://agentskills.io) standard:
   

skill-name/
├── SKILL.md # YAML frontmatter (name, description) + step-by-step instructions
├── references/ # Optional: detailed docs loaded only when needed
└── assets/ # Optional: templates, helpers, settings files


- **Frontmatter** tells the agent *when* to load the skill. The description is the trigger.
- **Body** is a numbered, decision-tree procedure — not prose. Every branch has an explicit outcome.
- **Settings externalized.** Specific names, lists, thresholds, and recurring items live in separate config files, not in the skill, so the skill is portable across owners and teams.
- **Versioned.** Each skill carries a personal version number for tracking local changes.

## Usage

1. Open a skill folder
2. Read `SKILL.md`
3. Copy the instructions / template
4. Replace the fictitious example with your own sample input and adapt to your tools

No installation or API key is required to read or adapt the examples.

## What I Bring

- **Workflow decomposition** — breaking a messy, multi-system process into discrete, testable agent steps with explicit decision trees.
- **Guardrail design** — building safety rules *into* the skill so the agent cannot accidentally send, overwrite, or guess.
- **Iterative refinement** — refining instructions through personal testing with edge cases: ambiguous name matches, missing folders, unsigned copies, conflicting records.
- **Portability** — skills written for any owner on a team, not one person, with specific data externalized to config files.

## Disclaimer

Provided for educational / personal learning purposes only. Review and adapt before any production use.

## License

MIT License - see [LICENSE](./LICENSE). Use, adapt, and share with attribution.

---

*Four skills. Four general workflows. Human approval for every external action.*   


   