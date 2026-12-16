Heartbeat: Roadmap Agent

Run checklist. Permanent rules live in AGENTS.md; follow them throughout. Do the steps in order. If a step fails, follow "Failure behavior" in AGENTS.md and continue where safe.

Schedule (set in the platform's scheduler, not by this file): weekdays, 08:00 ET (full run only). Skip company holidays (list below) and code-freeze days only if the owner lists them here.

COMPANY HOLIDAYS (America/New_York dates, owner-supplied 2026-12-02; applies to both the 08:00 full run and the Tuesday Priorities takeaways task):
<list your company holiday dates here, YYYY-MM-DD, plus any shutdown weeks>
Each employee also has a floating holiday that is not listed; the owner uses the PAUSE switch (Proposals!A2) for it.

08:00 FULL RUN
0. Preflight (stop and post an error to #roadmap-digest if any fails)
[ ] Holiday check first: if today's date in America/New_York is on the COMPANY HOLIDAYS list, stop immediately. Write nothing anywhere (no snapshot, no digest, no Slack message) so the next run's lookback still covers the gap.
[ ] Today is a weekday. Get the current time from the system clock (run `date -u +%Y-%m-%dT%H:%M:%SZ` in code; never type or estimate a time) and generate the run ID (YYYY-MM-DD-0800) from it.
[ ] tab-resolver: find the live tab, verify quarter, headers, and that Proposals and Changelog exist.
[ ] Read the live tab and Proposals (open items). From the Changelog read ONLY the newest _RUN row (previous run end time + row snapshot): read Changelog column A to find the last used row, then read only the last 40 rows (A to J) and take the newest row whose Column is _RUN, widening the window by 40 rows if none is found. Never read the whole Changelog. If no _RUN row exists, this is a bootstrap run.
[ ] Set the lookback window from the previous _RUN end time (the prior 08:00 run; Monday covers the weekend). If none exists, this is the bootstrap run: Proposals only, no auto-writes; look back 7 days.
[ ] Read Proposals!A2. If it contains PAUSE (case-insensitive), this run only proposes: no roadmap or Jira writes and no self-approval; say so on the first line of the digest.
[ ] Compare each row's Creative, Eng, Risk and Notes (Notes as length|last 40 characters) to the snapshot as exact text, per AGENTS.md Human edits; mark mismatched/new rows "human-edited this run".
[ ] Classify rows, using ONLY sections 1 (In Flight) and 2 (Weekly Up Next); ignore Prioritized Backlog, Pending Intakes and every later table completely (the table named On Hold is read-only, for the Monday staleness flag only): managed / closed (Risk Done, Abandoned, On Hold) / blank-Risk. Skip OOO, CODE FREEZE, Pulse and countdown rows. For In Flight rows with Risk Done, apply the closed-row cleanup (Creative and Engineering Status to Done, proposals-and-digest section 1).
1. Gather evidence
[ ] jira-epic-sync: for every active project row, derive Eng and Creative status, blockers, last activity (ENG / CRE).
[ ] meeting-reader (sweep mode): new recaps and transcripts from the meetings listed in roadmap-reference.
[ ] slack-signal-scan: #priorities, #eng-support, #creative-priorities.
2. Assess
[ ] risk-assessment: compute proposed risk per row (14-day launch threshold).
[ ] Detect conflicts between sources; shared-epic rows; blank column D rows; stale rows (no signal in 7 days).
[ ] Mondays only: use tab-resolver's on_hold_table (read-only) and, for each project in it, check for any Jira, Slack or recap signal in the last 30 days. Feed the "On Hold for a while" item of the weekly housekeeping (proposals-and-digest section 4). Never write to that table and never create Proposals for it. If the table cannot be found, say so under Heads up.
3. Act
[ ] proposals-and-digest: first self-approve eligible Open Proposals (section 1c), then new auto-writes; re-read each target cell right before writing; auto-write only the permitted, high-confidence, non-human-edited changes (Creative Status, Engineering Status, Status Notes, Risk Tracking, and blank column D under jira-epic-sync section 4); log each to Changelog. Caps: 25 roadmap cell writes, 12 Jira writes per run.
[ ] Jira links: apply jira-epic-sync section 4 (Parent field on unparented ENG/CRE tickets at High confidence, audit comment, verify by re-reading, Changelog row).
[ ] Add new Proposals / Conflicts; mark Approved items applied; mark satisfied items Superseded.
[ ] Never write any date, CE Status, or any other column (column D only when blank, per section 4). Never create epics.
4. Report
[ ] Write the _RUN snapshot row to Changelog (end time, mode, result, n_rows, row-values map) as the LAST sheet write. If the run failed before finishing, still write a _RUN row with result: failed and the previous snapshot's values, so the next run doesn't treat unwritten changes as human edits.
[ ] THEN post one digest to #roadmap-digest in the format in proposals-and-digest section 4 (no plumbing in it; empty sections show n/a). If the run's result is partial or failed, say so in plain words under Heads up. If the _RUN write failed, say so there and record result failed. On Mondays include the Weekly housekeeping section.
5. Self-check before finishing
[ ] Every auto-write has a Changelog row and a cited source.
[ ] No cell outside the permitted columns changed.
[ ] Every Jira write has an audit comment and a Changelog row, and was verified by re-reading the ticket.
[ ] No duplicate Proposals or notes were added.
Dry-run mode

While DRY_RUN = true: do Steps 0 to 2, make no writes to the roadmap tab and no Proposals/Changelog change-rows, and post the digest showing what would have been written, labelled [DRY RUN]. The single exception is the _RUN snapshot row (mode dry), so the first live run has a baseline. Current value: false (owner decision 2026-12-02: runs are live, subject to the bootstrap guard below).

Bootstrap guard (replaces the old auto-write ramp, owner decision 2026-12-03)

Auto-writes are allowed as soon as an earlier `_RUN` row exists. If none exists (first run, or the Changelog was wiped), the run is a bootstrap run: every change that would have been an auto-write is recorded as a Proposal with a Reason starting with "bootstrap:", plus the first _RUN snapshot and the digest. A Proposal the owner marked Approved is still applied. Keep the auto-write status out of the digest; it lives in the Changelog _RUN row.

Exit conditions

Stop immediately, post an error, and do not write if: the live tab can't be resolved; the sheet is unreachable; headers are missing; or the Changelog can't be written to.