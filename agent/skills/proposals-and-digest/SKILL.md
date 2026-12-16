---
name: proposals-and-digest
description: "Apply permitted auto-writes to the roadmap, log them to the Changelog, write the run snapshot, record Proposals and Conflicts on the Proposals tab, and post the run digest to Slack. Use as the final step of every run."
---

# Proposals and Digest

## 1. Decide: write vs. propose vs. skip
Scope (owner decision 2026-12-03): work only on sections 1 (In Flight) and 2 (Weekly Up Next) of the live tab. Never read for decisions, propose on, write to, or report on rows in Prioritized Backlog, Pending Intakes or any later table. Those rows do not appear anywhere in the digest. ONE read-only exception: the table named On Hold is read for staleness only (see the weekly housekeeping in section 4); never write to it and never create Proposals for it.

For each row/field, using outputs from the other skills:
| Situation | Action |
|---|---|
| Bootstrap: no earlier `_RUN` row exists in the Changelog (first run, or the Changelog was wiped) | **Proposal** instead of any auto-write. Start the Reason with `bootstrap:`. Check this row first. Applying a Proposal the owner has marked Approved is not an auto-write and is still done. |
| Permitted field, High confidence, no conflict, row not flagged human-edited, value differs, AND an earlier `_RUN` row exists | **Auto-write** |
| Permitted field but row flagged human-edited this run (snapshot mismatch or no snapshot), or Medium confidence | **Proposal** |
| Closed-row cleanup: row is in section 1 (In Flight) and Risk Tracking is `Done` | **Auto-write** `Done` to Creative Status and to Engineering Status, for whichever of the two currently holds any value other than `Done`, `-` or blank. This overrides the protected-status rule and the human-edit guard (the owner set Risk to Done, so the row being human-edited is the trigger). Do not touch CE Status, dates or Risk. Counts toward the write cap. Log it in the Changelog with reason `Risk is Done` |
| Closed row, Risk `Abandoned` | No write. List it in the weekly housekeeping under Rows to double-check when Creative or Engineering Status still shows open work (the owner decides what status Abandoned rows get) |
| Closed row, Risk `On Hold` | No write; reactivation Proposal only if evidence shows activity; not reported otherwise |
| Blank Risk | Risk is a Proposal; Eng/Creative/Notes follow the normal rows |
| Any date change | **Proposal** (always) |
| Sources disagree | **Conflict** entry; no write |
| Row has blank column D | Column D write rule in jira-epic-sync section 4 if it applies; otherwise `Needs Jira epic` entry with a ready-to-file epic request |
| Open Proposal of a writable type from an earlier run | Self-approval (section 1c) |
| ENG or CRE ticket has no parent and meets the High-confidence link rules (jira-epic-sync section 4) | Link it (set Parent, audit comment, Changelog row); counts toward the 12 Jira writes cap |
| ENG or CRE ticket matches a roadmap project but fails those rules | Listed under Unlinked tickets in the Monday housekeeping; `Unlinked creative ticket` entry if a human must link it |
| Umbrella epic (shared by several rows) | No status write, no Proposal; one digest line. A ticket naming exactly one of the sharing rows may still be linked to it (jira-epic-sync section 4) |
| Value already matches | Nothing |

Permitted fields: Creative Status, Engineering Status, Status Notes, Risk Tracking, plus column D (JIRA Epic) only when blank and only under jira-epic-sync section 4. All others: never write. Never write `Ready to Prioritize` to Creative Status or Engineering Status; Jira evidence for it is a Proposal only. The closed-row cleanup above is the only rule that may write `Done` over a protected status. Never auto-write a non-Done value over a sheet Creative or Engineering Status of `Done`: that is a Proposal (or a Conflict if the sources disagree), as decided by the owner on 2026-12-01.

## 1b. How to write rows to the Proposals and Changelog tabs
- Use `update_values` with an explicit range. Do NOT use `append_values`. First find the next empty row: read `Proposals!A1:A1000` (or `Changelog!A1:A1000`) with get_values and take the first empty row number N, starting the search at row 3 (row 2 is the PAUSE control row, never write data there). Then write the k new rows with `update_values` to `Proposals!A{N}:M{N+k-1}` (Changelog uses columns A to J). Re-read the written range to confirm it matches.
- Why: on 2026-12-02 the Sheets connector answered `append_values` with CONFIRMATION_REQUIRED ("Edit this spreadsheet?"), which a scheduled run cannot answer. `update_values` wrote without any confirmation on 2026-11-20.
- If ANY Sheets write returns CONFIRMATION_REQUIRED or asks for a human, do NOT retry in a loop and never wait for approval in a scheduled run. Stop writing, post the digest with an Errors line that names the tool and quotes the exact message, and finish the run with result `partial` or `failed`.

## 1c. Self-approval of Open Proposals (owner decision 2026-12-02)
The owner has delegated approval of routine Proposals to this agent, so the owner does not need to mark them Approved. On every run, before creating new Proposals, re-evaluate every Open Proposal whose Field is Creative Status, Engineering Status, Status Notes or Risk Tracking. Apply it (as an auto-write under section 2, logged in the Changelog, then set the Proposal Status to Superseded and Decided by to `Roadmapper`) only when ALL hold:
1. The target cell still equals the Proposal's Current value (otherwise a human changed it: mark Superseded with no write if it already equals Proposed, or leave it Open and note it).
2. The evidence still supports the Proposed value on this run (re-derive it; if the derived value now differs, update the Proposal instead of writing).
3. No guardrail applies: the value is not `Ready to Prioritize`; the target is not a protected status being overwritten; no date or CE Status; the row is not closed; there is no Conflict; and the value is not a non-Done value over a sheet `Done`.
4. The Proposal is not one of the human-only cases below.
Human-only (never self-approve, leave Open for the owner): Risk Tracking `Abandoned` or `On Hold`; the stale-epic Proposals (for example an epic that looks stale or abandoned in Jira while the row is active); any Conflict; any Proposal whose Type is Date change, Needs Jira epic or Suggested epic link (links are handled only by jira-epic-sync section 4).
A date-floor risk (Risk Tracking derived from the row's own target launch date and its Engineering Status, for example launch within a few days while Engineering is still Backlog) counts as High confidence even when the row has no epic. Risk driven by Slack or recap slip talk stays a Proposal.
Status Notes may be written from cited recap or Slack evidence: add one dated line with the source, High confidence only.
A Proposal the owner marked Approved is still applied as before and stays authoritative.

## 1d. PAUSE switch and write caps
- Read `Proposals!A2 (the control row; blank means not paused)` in the preflight. If it contains PAUSE (case-insensitive), this run only proposes: no roadmap cell writes, no Jira writes, no self-approval. Say so on the first line of the digest. The Changelog and Proposals tab writes and the `_RUN` row still happen.
- Cap: at most 25 roadmap cell writes per run (self-approvals plus auto-writes plus column D) and 12 Jira writes. Anything over a cap stays or becomes an Open Proposal and is listed in the digest as `deferred by cap`. Order writes by High confidence first, then by row order.

## 2. Auto-write
- Locate the row by key (`JIRA Epic | Project`) at write time, and re-read the target cell immediately before writing; abort that write (and create a Proposal) if it changed since the run started.
- Write plain text with the values API, one cell per change. Status Notes = existing text + newline + new line (no extra blank line if the cell already ends in a newline).
- Re-read the cell afterward to confirm it matches; log a mismatch as an Error.
- Log to **Changelog**: timestamp, run ID, roadmap tab, project, column, before, after, source link(s), reason, row ref.

## 2b. Run snapshot (last write of every run)
Take every timestamp (this end time, the Changelog Timestamp column and the run ID date) from the system clock: run `date -u +%Y-%m-%dT%H:%M:%SZ` in code. Never type or estimate a time. Append one Changelog row: `Timestamp | Run ID | Roadmap tab | _SYSTEM | _RUN | (blank) | {"end": "<ISO time>", "mode": "full|dry", "result": "ok|partial|failed", "n_rows": <number of project rows recorded>, "rows": {"<key>": ["<Creative>", "<Eng>", "<Risk>", "<Notes length>|<last 40 characters of Notes>"], ...}} | | |`. No hashes: store the actual cell text, trimmed. Key = normalized `JIRA Epic | Project` (trimmed, whitespace collapsed; a repeated key gets `#2`, `#3` in sheet order). Record the four managed cells **as they stand after this run's writes** (the values the agent just wrote, so its own changes never look like human edits). The next run reads the newest `_RUN` row for the lookback start time and for the human-edit check (see AGENTS.md → Human edits). This is the only Changelog write allowed in dry-run mode.

## 3. Proposals tab
Columns (already created, A–M): `Date | Run ID | Roadmap tab | Project | Type (Proposal / Conflict / Needs Jira epic / Unlinked creative ticket / Suggested epic link / Date change) | Field | Current | Proposed | Evidence links | Reason | Status (Open / Approved / Rejected / Superseded) | Decided by | Decided on`
Changelog columns (A–J): `Timestamp | Run ID | Roadmap tab | Project | Column | Before | After | Source link(s) | Reason | Row ref`
- Don't duplicate an open entry. Update its evidence instead.
- Entries stay until a human sets Status. When a human marks **Approved** on a change to Creative Status, Engineering Status, Status Notes, or Risk Tracking, apply exactly that change at the next run (it overrides the human-edit guard, not the closed-row rule) and log it. Approved entries of any other kind (dates, CE Status, new rows) are **never applied by the agent** (epic links are applied only under jira-epic-sync section 4): the human makes the change, and the agent marks the entry `Superseded` once the sheet reflects it.
- Auto-close an entry as `Superseded` if the sheet already reflects the proposed value.
- Also auto-close as `Superseded` (no sheet write; Decided by `Roadmapper`; Reason: "row is out of scope") any Open entry whose project row is not in sections 1 or 2 of the live tab (for example a row in Prioritized Backlog or Pending Intakes) or has moved out of them. Do this once per run before creating new Proposals, and count them in the digest summary only if more than 3.
- Also mark `Superseded` an Open `Needs Jira epic` entry once column D for that row holds an ENG or CRE key.

## 4. Digest (Slack, one message per run; format decided by the owner 2026-12-03)
Channel: the digest channel in roadmap-reference (#roadmap-digest, <DIGEST_CHANNEL_ID>). Readers may include people who do not know how the agent works. Write plainly. Operational failures that stop the run (preflight failure, sheet unreachable) post a short failure message to this same channel instead of the digest. Never post to #retired-digest-channel.

### Formatting rules
- Post with the Slack MCP tool slack_send_message (tool name mcp_slack_slack_send_message), never the central bot send_slack_message (it has no channel routes).
- The Slack tool takes standard markdown: bold is **double asterisks**, italic is _underscores_. Never use single asterisks for bold (they render as italic). Bullets use "- " and sub-bullets use "- " indented two spaces. Never write a list item as a long sentence when it has parts: split the parts into sub-bullets.
- Every link is a hyperlink with short text, written <url|text>. Jira: link text is the ticket key (ENG-1007), URL https://your-company.atlassian.net/browse/KEY. Slack evidence: <permalink|Slack thread>. Meeting evidence: plain "Teams recap, Priorities Review 12/1". The sheet footer links are <sheet-tab-url|Roadmap> and <proposals-tab-url|Proposals>. Never show a raw URL, a Slack message timestamp (ts), a run ID or a clock time. Use dates only (12/3).
- Leave out all plumbing: run ID, ramp count, write counts against caps, PAUSE status, snapshot notes, query windows, tool names. The Changelog tab holds those.
- Show every section every run. If a section has nothing, write "- n/a" under it. Do not omit it.
- Do not tag or mention people in the digest.

### Layout (always in this order)
**Roadmapper daily update | <weekday> <M/D>**
_Automated by the Roadmapper agent_
<one summary line: "2 updates · 1 new decision needed · 1 conflict">

**Updated today**
- **<Project>**
  - <field>: <before> → <after> (<source link>)
  - Note added: <the note text>
  - Jira link: <ticket key> now under <epic key>
(one top-level bullet per project; include self-approved Proposals and Jira links here; "- n/a" when none)

**Needs a decision**
- **New (N)**
  - <Project>: <the question, e.g. "mark Risk as Abandoned?"> <short reason with ticket key links>
- **Conflicts (N)**
  - <Project>: <what disagrees, in one line, with links>
- **Still open (N)**
  - <Project>: <a few words naming the open item> (Mondays: at most 5 sub-bullets, then "+N more, see Proposals". Tuesday to Friday: one sub-bullet reading "N items still open, see Proposals", plus a sub-bullet for any item that changed or appeared since the previous run)
(the three sub-groups always appear; "- n/a" under a sub-group with nothing)

**Watch list**
- **Launching soon or at risk**
  - <Project>: <launch date, status, why it is at risk>
- **Blocked or delayed**
  - <Project>: <what and which ticket>
(include "No recent activity" as a third sub-group only when a managed row launches within 14 days or is Delayed and has had no signal for 7 days; otherwise leave stale rows to the weekly housekeeping)

**Heads up**
- <only material issues: a source that could not be read, a write that was blocked and why, in plain words> or "- n/a"

<Roadmap|Proposals links on one line>

### Mondays only: add a **Weekly housekeeping** section before the links
- **Needs a Jira epic**: one sub-bullet per project (with the ready-to-file epic request: suggested summary, and that the owner supplies Type of Request, R&D and Software Cap)
- **No recent activity (7+ days)**: one sub-bullet per managed row (at most 5, then "+N more")
- **Rows to double-check**: Abandoned rows (Risk Abandoned) whose Creative or Engineering Status still shows open work, in In Flight or Weekly Up Next only (at most 5, then "+N more, see the roadmap"). Done rows never appear here: the agent closes them out itself and lists them under Updated today
- **Unlinked tickets** (ENG and CRE tickets the agent did NOT link, including keyword-only name matches): ticket key, summary, Jira status, matched project, the epic to link it to or what is missing (for example the row has no epic in column D yet), and the derived status if it were linked. Tickets the agent linked this run are not listed here; they appear under Updated today
- **On Hold for a while**: rows in the On Hold table with no Jira, Slack or recap signal for 30 or more days (at most 5, longest first, then "+N more"). One sub-bullet per project: <Project>, how long since the last signal or note, and any owner named on the row. Read-only: no writes, no Proposals. If the On Hold table could not be found, write "- n/a" and mention it under Heads up
- **Umbrella-epic rows**: one count line only
On Tuesday to Friday do not add this section; end the message with one line: "_Weekly housekeeping posts Mondays._"

### Other rules
- A run that changed nothing still posts the full layout with "- n/a" sections and the summary line "No updates today".
- Dry run: put "[DRY RUN]" at the start of the first line and describe what would have been written.
- Never show internal Info items (for example a roll-up that stayed the same) unless they change a decision.

## 5. Safety
- Include only what's needed. Paraphrase sources.
- On any write error, stop writing, report in the digest, and leave the Changelog accurate for what did succeed.
