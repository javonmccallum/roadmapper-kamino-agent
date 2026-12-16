---
name: risk-assessment
description: "Compute the Risk Tracking value for each managed roadmap row by combining date-based rules with Jira blockers and Slack/recap signals, using the sheet's existing risk labels. Use after the source skills have run, before writing."
---

# Risk Assessment

Method: **combined**. Date rules set a floor; qualitative signals can escalate above it.

**Scope:** only rows whose current Risk is `On Track`, `On Track - Tentative`, `Delayed`, or `Blocked` (managed rows). Rows with Risk `Done`, `Abandoned`, or `On Hold` are closed/human-controlled: never change them (flag inconsistencies or propose reactivation only). Rows with **blank** Risk: compute a suggestion but write it as a Proposal, never directly.

## Labels already used in column X (Risk Tracking)
`On Track`, `On Track - Tentative`, `Blocked`, `Delayed`, `On Hold`, `Done`, `Abandoned`. Use only these exact strings.

| Label | Who sets it |
|---|---|
| `On Track`, `On Track - Tentative`, `Delayed`, `Blocked` | **Agent may auto-write** (High confidence) |
| `Done` | Agent may auto-write only when Eng ∈ {Done, -}, Creative ∈ {Done, -}, **and CE Status = `Live`** (CE is human-entered, so it confirms the launch) |
| `On Hold`, `Abandoned` | **Human only.** Agent proposes if Jira/Slack/recaps indicate it; never writes and never self-approves the Proposal (owner decision 2026-12-02) |

Observed convention: `On Track - Tentative` is used when timelines aren't finalized (dates TBD, pending approvals, scope unsettled).

## Step 1: Date-based floor
Read Target Launch (ENG Deploy); if blank, fall back to Test Launch Date (both read-only). Dates are free text in mixed formats: `Nov-18`, `Dec-2`, `9/3`, `6/16/2026\nENG Deploy`, `Jun 3\nENG Deploy`. Strip suffix text like `ENG Deploy`. Most have no year: choose the year that places the date nearest the tab's quarter (e.g. `Jan-7` on `Q4.2026.Roadmap` = Jan 7, 2027; `Sep-2` = Sep 2, 2026). Treat `TBD`, `N/A`, `See Gantt Chart...`, blank, or anything unparseable as "no date". Ranges like `11/16 - 11/18` in timeline columns are never used for the floor.

| Condition | Floor |
|---|---|
| Launch date is before today (strictly) and Eng/Creative not Done | `Delayed` |
| Launch within **14 days** and Eng not in {In QA, Ready for Release, Done} | `On Track - Tentative`, and list in the digest as "launch at risk" |
| No usable date, or Creative in {Pending Partner Feedback, Internal Implementing Edits} with launch inside 14 days | `On Track - Tentative` |
| Otherwise | `On Track` |

Confidence: a risk value that comes only from this date floor (the row's own launch date plus its Engineering and Creative Status) is High confidence even when the row has no Jira epic. A risk raised only by Slack or recap slip talk is at most Medium and stays a Proposal.

## Step 2: Signal escalation
Raise (never lower) when:
- A Jira child is `Blocked` → `Blocked`
- Slack/recap signals report a slip → `Delayed` (and create a **date Proposal**); a blocker or unresolved dependency → `Blocked`; medium+ confidence required
- Scope grew materially near launch → `On Track - Tentative`

## De-escalation
Lower risk only on objective evidence the cause is gone (blocker cleared in Jira, approvals received per Jira/recap, date rule no longer triggered). Don't de-escalate on Slack optimism alone.

## Writing
- Auto-write only if High confidence and no conflicting source.
- For rows that share an umbrella epic with another row, don't use that epic's blockers or status for risk; Slack/recap signals can still raise a Proposal. Never auto-write risk for rows flagged human-edited this run (snapshot guard in AGENTS.md).
- Append a note line when risk changes: `11/17 Update: Risk → Blocked (ENG-1008 blocked)`.
- If signals imply the date is wrong, create a **date Proposal**; never change the date.

## Output
`{ row, floor, escalations[], proposed_risk, writable (auto|proposal|human-only), confidence, evidence[] }`
