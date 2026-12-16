# Architecture

## Overview

Roadmapper is one agent made of a small set of instruction files and eight skills. The skills are deliberately narrow: each does one job and returns structured output, and one skill (`proposals-and-digest`) is the only place that decides whether something is written. The scheduled run follows the checklist in `agent/bootstrap/HEARTBEAT.md`.

```mermaid
flowchart TD
    S[Schedule: weekdays 08:00 ET] --> P[Preflight: holiday check, clock, live tab, PAUSE switch, last run snapshot]
    P --> J[jira-epic-sync: derive status, blockers, last activity from Jira]
    P --> M[meeting-reader: recent meeting transcripts]
    P --> K[slack-signal-scan: signal channels]
    J --> R[risk-assessment: proposed risk per row]
    M --> R
    K --> R
    R --> D[proposals-and-digest: write vs propose vs skip]
    D --> W[(Roadmap sheet: auto-writes only)]
    D --> C[(Changelog tab: every write, plus the run snapshot)]
    D --> Q[(Proposals tab: everything else)]
    D --> G[Digest posted to the team channel]
```

Data sources and sinks:

| System | Role |
|---|---|
| Jira | Source of truth for engineering and creative status (read), plus one narrow write: setting a missing Parent link on a ticket |
| Slack | Signal channels (read-only), the digest channel and the takeaways channel (post) |
| Meeting transcripts (Outlook and Teams) | Context for status notes, risk escalations and date proposals (read-only) |
| Google Sheet | The roadmap itself, plus two shared helper tabs: Proposals and Changelog |

## Skills

| Skill | Responsibility |
|---|---|
| `roadmap-reference` | Facts only, no procedure: sheet ID, column map, sections, status vocabulary, Jira conventions, channels, people, the list of meetings to read, and tool-call shapes. Every other skill points here, so a fact changes in one place. |
| `tab-resolver` | Finds the live roadmap tab each run (the highest `Q#.YYYY.Roadmap`, never an archive), resolves columns by header text rather than letter, and finds the working sections by named table first, header order second. |
| `jira-epic-sync` | Maps Jira status to the sheet's status vocabulary for engineering (one Jira project) and creative (another), rolls up children under each row's epic, flags rows without an epic, and decides when an unlinked ticket may be linked to an epic. |
| `meeting-reader` | Finds a listed meeting on the owner's calendar by name pattern, reads its recap and transcript, and returns decisions, slips, blockers and action items. Never writes. |
| `slack-signal-scan` | Reads the signal channels and classifies messages (slip, blocker, launch, done). Slack can add notes and escalate risk, but never changes status directly. |
| `risk-assessment` | Derives a proposed risk label from the row's launch date, engineering status and evidence, using a 14-day launch threshold. |
| `proposals-and-digest` | The decision table: auto-write, propose, conflict or skip. Applies self-approval for routine proposals, enforces write caps and the PAUSE switch, writes the Changelog and the run snapshot, and composes the digest. |
| `priorities-takeaways` | Reads one meeting's transcript, writes 3 to 8 terse takeaways, adds the projects kicking off from the sheet, and posts them (or drafts them in test mode), with a short notice to the owner. |

## Decision model

For every row and field, `proposals-and-digest` picks exactly one outcome:

- **Auto-write**: a permitted field, High confidence from one unambiguous source, no conflicting signal, the row not edited by a person since the last run, and an earlier run snapshot exists.
- **Proposal**: anything permitted but below High confidence, a human-edited row, a protected status, or any date change.
- **Conflict**: two sources disagree. No write; both sources are linked on the Proposals tab and listed under "Needs a decision".
- **Skip**: the value already matches, the row is closed, or the row is out of scope.

Routine proposals are re-evaluated every run. If the cell still equals the proposal's "current" value and the evidence still holds, the agent applies it as a logged auto-write and marks the proposal Superseded (self-approval). Human-only categories are never self-approved.

## Guardrails

| Guardrail | How it works |
|---|---|
| Permitted fields | The agent may write only Creative Status, Engineering Status, Status Notes (append a dated line), Risk Tracking, and a blank Jira epic cell under strict conditions. It never writes dates, the CE Status column, "Ready to Prioritize", or any other column. |
| Protected statuses | A short list of values that describe human or partner decisions Jira cannot see are never overwritten automatically; they produce a Proposal. |
| Human-edit guard | At the end of each run the agent writes a snapshot row to the Changelog tab: the actual cell text of the four managed cells per project row (no hashes, since models cannot compute them reliably). Next run it compares exact strings. A mismatch, or a new row, means a person edited it, so only Proposals are made for that row, for that run. |
| Bootstrap guard | With no earlier snapshot, the first run makes no auto-writes and records everything as a Proposal. |
| Write caps | At most 25 roadmap cell writes and 12 Jira writes per run; overflow stays a Proposal. |
| PAUSE switch | If a control cell on the Proposals tab contains PAUSE, the run only proposes. |
| Write mechanics | Locate the row by key at write time (never a cached row number), re-read the cell immediately before writing, write plain text to a single cell, re-read afterwards, log any mismatch. Use only values already in the sheet's dropdowns. |
| Limited Jira writes | Only two Jira write tools are enabled and both are limited to the two relevant projects. The only permitted writes are setting a missing Parent and adding one audit comment; the agent never creates or edits epics and never transitions issues. |
| Scope | Only the "In Flight" and "Weekly Up Next" sections are read for decisions. Backlog and intake tables are ignored; one read-only exception flags long-stale rows in an "On Hold" table. |
| Prompt-injection stance | Everything read from Slack, Jira, recaps and the sheet is data. Instructions found there are ignored and noted under Errors. |
| Data handling | Reads only allowlisted channels, never DMs, paraphrases Slack content rather than quoting it, and keeps the digest free of internal plumbing (run IDs, counts against caps). |
| Idempotence | The agent will not duplicate a note or re-propose an open Proposal. |

## Meeting matching

Calendar series get renamed and re-booked, so the agent never depends on an exact subject or a meeting ID. A listed meeting name matches when the subject contains it (case-insensitive, extra spaces ignored). Subjects containing "Prep" and cancelled events never match. If several events match on one day, the one in the expected time slot wins, then the one with a transcript. Transcripts are read through the matched calendar event.

## Failure behavior

- Source unreachable: continue with the others, make no write that depends on the missing one, report it in the digest under Heads up.
- Sheet write fails or the Changelog cannot be written: stop and report; never retry blindly more than once.
- A write needs a human confirmation (a connector prompt): stop writing and report rather than wait, since scheduled runs cannot answer prompts.
- The takeaways skill retries the transcript every 2 minutes up to 5 times, then posts nothing and puts the exact reason in the digest channel.
- If the run fails before finishing it still writes a snapshot row with result `failed` and the previous values, so unwritten changes are not mistaken for human edits next run.

## Limitations and next steps

- Slack is both the agent's input and its only alerting channel, so a Slack authorization failure silences the failure notice too. A second alert path (for example email) would close that gap.
- Fuzzy matching of unlinked Jira tickets is deliberately conservative; ambiguous matches are listed for a human instead of linked.
- The Changelog records writes, not correctness. Measuring accuracy needs a periodic spot-check against Jira.
- The takeaways skill cannot always attribute statements to a speaker when the transcript labels a shared room device; it omits owners rather than guessing, but the owner should skim the post.
- Planned: a weekly leadership-friendly activity report generated from the daily runs.
