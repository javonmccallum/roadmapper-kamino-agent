---
name: jira-epic-sync
description: "Link each roadmap row to its Jira epic (column D) and derive Engineering Status (ENG issues) and Creative Status (CRE issues) from Jira. Use on every run to compute proposed status values, flag rows without an epic, and report unlinked creative tickets."
---

# Jira Epic Sync

Jira projects and column facts: see the roadmap-reference skill. Hard rule: this skill never produces a write of `Ready to Prioritize` for Creative or Engineering Status; Jira evidence for it is a Proposal only.

## 0. Which rows
Only **managed** rows (Risk `On Track` / `On Track - Tentative` / `Delayed` / `Blocked`) and blank-Risk rows (Eng/Creative/Notes only). Skip `Done` / `Abandoned` / `On Hold` rows: Done rows in In Flight are closed out by the closed-row cleanup in proposals-and-digest section 1 (no Jira derivation needed), Abandoned rows are only reported in the weekly housekeeping, and On Hold rows only get a reactivation Proposal if Jira shows activity (see AGENTS.md). Work only on sections 1 and 2 of the live tab. Normalize column D first: trim spaces/newlines and extract `ENG-\d+` or `CRE-\d+`; values such as `N/A  ` or `N/A \n(no creative/ENG)` are "no epic".

## 1. Row → Jira link
| Column D value | Meaning | Action |
|---|---|---|
| `ENG-#####` | Engineering epic | Derive Eng (and Creative via step 3) |
| `CRE-####` | Creative-only row | Derive Creative only; leave Eng alone |
| `N/A`, `N/A (no creative/ENG)`, `-` | Intentionally no epic | Skip Jira; don't flag |
| Blank | Missing | If exactly one clear existing ENG epic matches, write it to column D under section 4. Otherwise flag `Needs Jira epic` and give a ready-to-file epic request in the digest (this agent never creates epics) |
| Key shared with any other row (active or closed) | Intentional umbrella epic; children span several projects | No Eng/Creative/Risk derivation from it; no Proposals; one digest line. Tickets can still be linked to it under section 4 when the ticket names exactly one of the rows sharing it |

Never write a link or status from a loose name match. The only link writes allowed are the ones in section 4.

## 2. Engineering Status (children of the ENG epic)
Fetch children with `parent = <epic>` (include Bug, Front-End, Back-End, Data Engineering issue types). Ignore `Abandoned` children when rolling up. Observed ENG statuses: Backlog, Ready to Prioritize, To Do, In Progress, Code Review, Internal Review, QA Checkout, Ready for Release, Blocked, Done, Abandoned.

Roll-up, evaluated top to bottom (first match wins), writing only values already used in the sheet:
| Children (excluding Abandoned) | Sheet Engineering Status |
|---|---|
| Any `Blocked` | `Blocked` (the sheet's Engineering Status dropdown includes `Blocked`; owner decision 2026-12-01). Still list the blocking ticket in `blockers[]` |
| All `Done` | `Done` |
| All `Done` or `Ready for Release` (≥1 Ready) | `Ready for Release` |
| Any `QA Checkout` | `In QA` |
| Any `In Progress`, `Code Review`, `Internal Review` | `In Progress` |
| All `Ready to Prioritize` | No auto-write. Never write `Ready to Prioritize`; create a Proposal for the owner instead |
| All `Backlog` / `To Do` / `Ready to Prioritize` | `Backlog` |
| No children | No change; flag `Epic has no children` |

## 3. Creative Status (CRE issues)
Team convention: every CRE ticket for a roadmap project should be linked to its ENG epic. In practice some aren't (in a recent sample, 4 of 6 had no parent), and that is a **CE-team data error**, not a reason to guess. Resolve a row's creative tickets from links only:
1. CRE issues whose parent is the row's epic.
2. CRE issues with an issue link to the epic or to a child of the epic.

**Unlinked tickets:** a CRE issue with neither, whose summary clearly names a roadmap project (e.g. `Cart | Example Offer Price Increase`), is an unlinked ticket. If it meets the High-confidence link rules in section 4, the agent links it (parent write). Otherwise it is listed in the Monday housekeeping under "Unlinked tickets" (key, summary, suggested epic) and is **not used for status auto-writes** (see "Unlinked ticket name matching" below for how it can still support Proposals). CRE issues matching no roadmap project are ignored. Check recently updated CRE issues (last 14 days) for this.

Observed CRE statuses: To Do, In Progress, Internal Review, Initial partner Review, Ready to Share, Implementing Partner Edits, Ready to Prioritize, Done. Observed issue types: Design, Content, Task.

### Per-ticket status mapping (owner-confirmed 2026-12-01)
| CRE ticket status | Sheet Creative Status |
|---|---|
| `In Progress`, `Internal Review` | `In Progress` |
| `Initial partner Review` | `Pending Partner Feedback` |
| `Ready to Share` | `Internal Implementing Edits` |
| `Implementing Partner Edits` | `Internal Implementing Edits` |
| `Ready to Prioritize` | `Ready to Prioritize` (never written; see below) |
| `Done` | `Done` |
| `To Do` | no mapping; see roll-up |
| `On Hold` | `On Hold` is a human-controlled value: never auto-write it. If every open ticket for the row is `On Hold`, create a Proposal for `On Hold`; otherwise ignore the `On Hold` ticket in the roll-up. |
| `Abandoned` | Ignored in the roll-up, as Abandoned ENG children are. If EVERY ticket for the row is `Abandoned`, create a Proposal for `Abandoned` instead of writing it. |
| `Blocked` | `Blocked` (the sheet's Creative Status dropdown includes `Blocked`; owner decision 2026-12-01) |
Any other unlisted CRE status is never guessed: list it under Errors/skips with the ticket key and make no write for that row.

### Roll-up per row (first match wins)
0. Any ticket `Blocked` -> `Blocked` (checked first).
1. Any ticket `In Progress` or `Internal Review` -> `In Progress`.
2. Else, look only at open tickets (not `Done`). If at least one maps through the table above and they all map to the SAME sheet value -> that value. If they map to MORE THAN ONE distinct value -> no auto-write; create a Proposal that lists each ticket key, its Jira status and its mapped value. `To Do` tickets are ignored while another open ticket maps.
3. Else, if all tickets are `Done` -> `Done`.
4. Else, if all tickets are `To Do` -> no auto-write; Proposal (`Ready to Pull` vs `Backlog` is a human call).
5. No tickets found -> no change; flag `No creative tickets found` if the sheet shows work in progress.

### Writing rules for the derived value
- Derived value equals the sheet value: do nothing.
- Derived `Ready to Prioritize`: NEVER write it; create a Proposal for the owner (the owner sets that status).
- The sheet currently holds a protected value (`Pending Partner Feedback`, `Internal Implementing Edits`, `On Hold`, `Ready to Pull`, `Ready to Prioritize`) and the derived value differs: never overwrite; create a Proposal (see AGENTS.md -> Protected statuses).
- The sheet holds a non-protected value and the derived value is `Pending Partner Feedback`, `Internal Implementing Edits` or `Blocked`: this may be auto-written only when confidence is High (see the other guard rails).
- `In Approvals` still has no Jira equivalent: never derive it, never overwrite it.
- NEVER auto-write over a sheet Creative Status of `Done` with a non-Done derived value (and the same for Engineering Status). A row that is Done in the sheet while Jira shows open work is a Proposal (or a Conflict if the sources disagree), listing the ticket keys, their Jira statuses and the derived value. Owner decision 2026-12-01. This applies to managed rows and blank-Risk rows. Closed rows (Risk `Done`, `Abandoned` or `On Hold`) stay read-only under AGENTS.md (the one exception is the closed-row cleanup for In Flight Done rows in proposals-and-digest section 1): no Jira-derived write and no Proposal.

## Jira search paging and coverage
- searchJiraIssuesUsingJql returns at most 100 issues per page. ALWAYS pass maxResults as the number 100, and keep calling with the nextPageToken from the previous response until isLast is true. Never stop after the first page.
- Page cap: 10 pages per query. If a query still has more, narrow it (add `updated >= -14d`, or split by epic) and list it under Errors/skips. Never truncate silently: report pages read and issues counted for each query.
- Engineering: batch the epics. Run `parent in (<EPIC1>, <EPIC2>, ...)` queries in chunks of at most 40 epics (view full, fields summary, status, parent, issuetype, updated), each paged to the end, together covering EVERY active row's epic (all of them, not a sample). Group the results locally by each issue's parent key. If a chunk is rejected (for example the JQL is too long), split it in half and retry once; if it still fails, fall back to one `parent = <EPIC>` query per epic for that chunk. Report per chunk: epics included, pages read, issues counted.
- Creative: run ONE paged query `project = CRE AND updated >= -14d ORDER BY updated DESC` with view full and fields summary, status, parent, issuelinks, updated. Build the epic-to-ticket map locally from `parent` and `issuelinks`. If you use `issue in linkedIssues(<EPIC>)` queries instead, run one for EVERY epic, never a subset.
- Report coverage in the output: queries run, pages read, issues counted, and any epic or query that was not fully covered.

## Unlinked ticket name matching (owner decision 2026-12-01)
Ticket names are not kept consistent, so an unlinked ENG or CRE ticket is often the right ticket for a project. This replaces the old "never use unlinked tickets" rule, with these limits:
- Candidate pool: ENG and CRE tickets with no `parent` or issue link to the row's epic and `updated >= -14d`. Reuse the paged queries above, and add one paged `project = ENG AND updated >= -14d` query with fields summary, status, parent, issuelinks, updated, issuetype. Match locally.
- Match: the ticket summary shares at least 2 distinctive words with the row's Project text (column E), or contains the full Project text or the epic key. Compare case-insensitively and ignore punctuation. Ignore generic words and site/component names (cart, mlp, ngc, bau, mocks, design, content, update, test, offer, v1, hero, infr, and prefixes such as `CONTENT |`, `FE |`, `DESIGN |`).
- The ticket must match exactly ONE active roadmap row. If it matches several rows, or its key is already linked to another row's epic, do not use it: list it as ambiguous.
- Confidence is at most Medium (except the High-confidence link rules in section 4, which allow a parent link only), so NEVER auto-write Engineering Status, Creative Status, Risk Tracking or Status Notes from a name-matched ticket. Use it only to (a) create a Proposal for a status change that shows the derived value (mapped with the tables above), (b) propose a Status Notes line, and (c) suggest linking the ticket to the epic.
- Do not include name-matched tickets in the roll-up above. Show a separate "if included" derived value next to the normal one when they differ.
- Digest: list each one that was NOT linked in the Monday weekly housekeeping under "Unlinked tickets" (never in the daily digest) with key, summary, Jira status, matched project, the epic to link it to or what is missing (for example the row has no epic in column D yet), and the derived value. Tickets the agent linked this run go under "Updated today" as "Jira link: <ticket> now under <epic>". Keep the existing `Unlinked creative ticket` Proposal type for tickets that still need a human to link them.

## 4. Jira writes and column D (owner decision 2026-12-02)
Permitted Jira writes, and nothing else: set the Parent field on a CRE or ENG ticket (editJiraIssue) and add one audit comment to that ticket (addCommentToJiraIssue). Both tools are limited to projects ENG and CRE. Never transition an issue, create an issue or epic, change any other field, or change an existing parent.

### Parent link (High confidence only)
This covers both CRE and ENG tickets, found by the unlinked-ticket queries above on every run. Keyword-only (Medium) matches are never linked. All of these must hold for a write. If they do not, but there is ONE clear likely target epic, create a `Suggested epic link` Proposal ("link <ticket> to <epic>", with the evidence and which rule failed) instead of writing, and also list the ticket in the Monday "Unlinked tickets" list marked "proposed". Do not create a second Proposal for a ticket that already has an Open one. If there is no clear target, only list it. All of these must hold for a write:
1. The ticket has no parent (re-read it with getJiraIssue immediately before writing).
2. Evidence is one of: (a) the ticket has an issue link (for example "Work item split") to a ticket whose parent is an ENG epic on a roadmap row; or (b) the ticket summary contains the row's full Project text (column E) or the epic key.
3. It resolves to exactly ONE active roadmap row and ONE epic. Ambiguous means no write. Shared epic: when several rows share the epic (umbrella epic), link only if the ticket summary contains the full Project text of exactly ONE of those rows (evidence (b)); evidence (a) alone is not enough, and a summary naming none or several of them means no write. Linking to a shared epic never produces a derived Eng/Creative status.
4. The target is an ENG epic (column D of the matched row; never a CRE key, never an epic you would have to create) that is not Done or Abandoned, on a row that is not closed (Risk Done, Abandoned or On Hold). If the clear target is a Done or Abandoned shared epic (for example a Done ticket naming a row whose epic closed), do not write; make the `Suggested epic link` Proposal described above. A matched row with a blank or N/A column D has no target: list the ticket under "Unlinked tickets" with "row has no epic yet"; it links on a later run once the owner fills in column D.
5. The PAUSE switch is not set (see AGENTS.md).
Steps: editJiraIssue to set parent to the epic key; re-read the issue and confirm the parent now equals the epic (if not, stop all Jira writes this run and report); addCommentToJiraIssue with "Roadmapper linked this ticket to <EPIC> (<reason>). To undo, clear the Parent field."; log the change in the Changelog with before (no parent) and after (epic key) plus the ticket key. If editJiraIssue is rejected (for example the ticket is Done and its workflow locks edits), do not retry or work around it: list the ticket under Errors/skips with the error. Each linked ticket (parent edit plus audit comment) counts as 1 toward the cap of 12; report the rest as Proposals. A newly linked ticket affects derived statuses only from the NEXT run.

### Column D (JIRA Epic)
Write the epic key into column D only when ALL hold: the cell is blank (never N/A, "-" or any existing value); the row is managed (not closed); exactly one existing ENG epic matches the Project text (normalized, case-insensitive, punctuation ignored, summary equals or contains the Project text or the reverse, with generic words ignored as in the name-matching list); that epic key is not on any other row; the epic is not Done or Abandoned unless the row's statuses are Done; confidence is High. The new link only takes effect on the NEXT run: do not derive statuses from it in the same run. Log in the Changelog. If zero or several epics match, do not write: flag `Needs Jira epic` and put a ready-to-file request in the digest (suggested summary = the Project text; ask the owner for Type of Request, R&D and Software Cap). This agent never creates epics.

## Guard rails
- If derived value equals the sheet value, do nothing.
- A reopened issue after a prior `Done` is a conflict; no write.
- Epics with unusually few children for a large project: propose, don't write.
- Never write CE Status.

## Output per row
`{ row, epic_key, eng_derived, creative_derived, creative_link_method (parent|link), confidence, evidence[], blockers[], last_activity, flags[] }` plus separate lists `unlinked_tickets[]` and `linked_tickets[]` (ticket, epic, evidence).
