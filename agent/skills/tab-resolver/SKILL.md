---
name: tab-resolver
description: "Determine which tab of the roadmap spreadsheet is the live quarterly tab and map its columns before any read or write. Use at the start of every run, and whenever a tab name, gid, or column location is needed."
---

# Tab Resolver

The roadmap tab is duplicated every quarter and renamed (e.g. `Q4.2026.Roadmap` → `Q1.2027.Roadmap`). The old tab is kept as read-only history. Never hardcode a tab name or gid.

## Steps
1. List all tabs in the spreadsheet (`get_spreadsheet`, titles and sheet IDs only).
2. Keep tabs matching `^Q([1-4])\.(\d{4})\.Roadmap$`.
3. The live tab is the one with the highest (year, quarter).
4. Sanity check against today's date (Q1 = Jan–Mar, Q2 = Apr–Jun, Q3 = Jul–Sep, Q4 = Oct–Dec):
   - Live tab quarter == current quarter: proceed.
   - Live tab is the previous quarter and today is within the first 14 days of the new quarter: proceed, but add a digest warning "New quarter tab not found yet."
   - Anything else: **stop.** Post an error to #roadmap-digest (the owner channel, never the digest channel). Make no writes.

   Archived tabs carry an `(ARCHIVE)` suffix (e.g. `Q3.2026.Roadmap (ARCHIVE)`) and are excluded by the exact-match regex. Ignore every other tab (Timeline, Backlog, Planning, etc.).
5. The header row is **row 3** (rows 1–2 are blank/spacer). Resolve columns by normalized header text (trim; collapse newlines): `JIRA Epic`, `Project`, `Creative Status`, `Engineering Status`, `CE Status`, `Status Notes`, `Target Launch (ENG Deploy)`, `Test Launch Date`, `Risk Tracking`, plus the date columns for read-only use. Note `UAT` appears twice (`UAT Timeline` and `UAT`): match exact header text, not prefix. If a required header is missing, stop and alert. Column facts and the current mapping: see the roadmap-reference skill (verify against the live headers, don't assume).
5b. Find the sections by the sheet's NAMED TABLES first (owner decision 2026-12-03; verified 2026-12-03): get_spreadsheet with fields ["sheets.tables"] (the response can be huge, so read only the tables of the live tab). On the live tab the tables are named with a quarter prefix, for example `Q4 2026 In Flight`, `Q4 2026 Weekly Up Next` and `On Hold`. Match by the name ENDING (`In Flight` = section 1, `Weekly Up Next` = section 2, `On Hold` = the On Hold table; the others, `Pending Intakes` and `Prioritized Backlog`, are out of scope). Each table gives its row range (startRowIndex is the 0-based header row; data rows follow it). If the tables call fails or an expected name is missing, fall back to the order of the repeated header rows (1 = In Flight, 2 = Weekly Up Next) and add the warning "sections found by header order". If the two methods disagree on a section's first row, trust the named table and add a warning.
6. The tab has repeated header rows further down (Ready to Prioritize/Backlog sections). Treat each repeated header row as a section boundary and **re-resolve columns from that section's header row**: the lower headers are not identical (the main section has `Creative Approvals Start`/`Creative Approval Deadline`; a lower one has `Creative Approvals`/`Creative Hand-Off`; the first repeated header stops at `Status Notes`). The columns the agent uses (`JIRA Epic`, `Project`, `Creative Status`, `Engineering Status`, `CE Status`, `Status Notes`, `Target Launch (ENG Deploy)`, `Test Launch Date`, `Risk Tracking`) must resolve in every section; if one doesn't in a section, skip that section's rows and report it. Project rows are those with a non-empty Project (E) and, in the main section, Workflow (A) too. Rows without Workflow in lower sections are valid if Project plus at least one status column is filled. Always skip OOO/CODE FREEZE/Pulse/countdown rows (Project text matching `OOO`, `CODE FREEZE`, `VRC Pulse`, `Countdown`, with no status values). A row whose Project text contains one of these words but that has a status value or a Jira epic (for example "12/8 Digital VRC Pulse") is a real project row: do NOT skip it.
   - Project row definition (use EXACTLY this every run, so the row set is identical from run to run): scan every row of section 1 (In Flight) and section 2 (Weekly Up Next) only, from the first header row down to the third header row (owner decision 2026-12-03: Prioritized Backlog, Pending Intakes and later tables are out of scope; the On Hold table is separate, see Output). A row is a project row when Project (column E) is non-empty, is not a header row (its Project text is not literally "Project"), AND at least one of Workflow (column A), Creative Status (column I) or Engineering Status (column J) is non-empty. Apply the OOO / CODE FREEZE / Pulse / Countdown exclusion only to rows with no status values. Report the resulting count as n_rows and compare it with the n_rows in the newest _RUN row: a difference of more than 3 is a warning in the digest. The first run after 2026-12-03 will differ because the scope shrank: ignore that one warning.
7. Resolve the shared `Proposals` and `Changelog` tabs by name. They are single tabs across quarters, with a `Roadmap tab` column. They already exist at the far right of the spreadsheet. The agent never creates tabs; if either is missing, stop and alert.

## Output
`{ live_tab, quarter, column_map_per_section, section_index, proposals_tab, changelog_tab, warnings[] }`
`on_hold_table` (read-only: the table named On Hold, found by its sheet table name or its label row, with its range and resolved columns; null if not found, with a warning). It is read only for the Monday staleness flag, never written, and never counted in n_rows or the snapshot.
`section_index` numbers the sections by the order of their header rows: 1 = In Flight, 2 = Weekly Up Next, 3+ = everything after (backlog and other tables).

## Rules
- Never write to any tab other than Proposals and Changelog (and the live tab's permitted columns).
- Never read from history tabs for decisions, except to look up a project's prior-quarter notes when asked.
