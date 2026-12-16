---
name: roadmap-reference
description: "Shared facts for every Roadmapper skill: roadmap sheet ID, column map, section order, status vocabulary, Jira keys and URLs, Slack channels and people IDs, and the meeting list. Read this before any skill that touches the roadmap, Jira links, Slack mentions, or meetings. Contains no procedure."
---

# Roadmap Reference

Single source for facts shared across skills. Other skills point here instead of repeating these. When a fact changes, change it here only. This skill holds facts, not steps.

## Sheet
- Spreadsheet: "Team Roadmap", ID <SPREADSHEET_ID>
- Owner: the owner (owner@example.com)
- Live tab: always found by tab-resolver (pattern Q#.YYYY.Roadmap, highest year and quarter, never an ARCHIVE tab). Never hardcode a tab name or gid.
- Single shared tabs across quarters: Proposals, Changelog.

## Columns (resolve by header text, never by letter; letters shown for orientation only)
A Workflow, B Priority, C Intake Date, D JIRA Epic, E Project, F Goal, G Product Owner, H Theme, I Creative Status, J Engineering Status, K CE Status, L Status Notes, M-W dates and timelines (Target Launch (ENG Deploy) and Test Launch Date among them), X Risk Tracking, Y Partner Creative Approval, Z UAT, then the Gantt grid.
- Column G (Product Owner) holds full names separated by a newline or run together with spaces. Split them with the people list below.

## Sections on the live tab (in order, each starts at a repeated header row)
1. In Flight (header on row 3)
2. Weekly Up Next (second header row)
3. Everything after the third header row: Prioritized Backlog, Pending Intakes, On Hold, and any others.
- Sections are identified by their ORDER of header rows, not by a label in a cell.
- ALL Roadmapper work (reconcile, writes, proposals, digest, housekeeping) uses sections 1 and 2 only. Section 3 onward (Prioritized Backlog, Pending Intakes and any others) is out of scope and must never be reported (owner decision 2026-12-03). ONE exception, read-only: the table named On Hold is read for staleness only (owner decision 2026-12-03): never written to, no Proposals, no status changes. Find it by its table name (get_spreadsheet fields ["sheets.tables"]) or by its label row; if it cannot be found, say so under Heads up and skip it.
- Skills that need only current work (for example priorities-takeaways) use sections 1 and 2 and ignore section 3 onward.
- If fewer than three header rows exist, or section 1 or 2 is unusually short or empty, report it as a warning. Never guess.

## Status vocabulary
- Allowed dropdown values in the sheet (read from its data validation on 2026-12-01).
  - Creative Status (I): -, Abandoned, Backlog, Blocked, Deprioritized, Done, In Progress, On Hold, Pending Partner Feedback, Internal Implementing Edits, Ready to Prioritize, Ready to Pull, Research, UXR.
  - Engineering Status (J): -, Abandoned, Backlog, Blocked, Deprioritized, Done, partner Dev Work Only, In Progress, In QA, In UAT, On Hold, Pending Partner Feedback, Pending Stakeholder Approval, Post-Release Validation, Internal Implementing Edits, Ready for Release, Ready to Prioritize, Ready to Pull, Research, Research / Scoping, UXR.
  - Only write values from these lists.
- Ready to Prioritize means the project is going to Thursday creative or engineering refinement. Humans set it. Agents never write it.
- Protected values (never auto-overwrite; propose instead): Pending Partner Feedback, Internal Implementing Edits, On Hold, Ready to Pull, Ready to Prioritize.

## Jira
- Base URL for epic links: https://your-company.atlassian.net/browse/<KEY>
- ENG-##### = engineering epic. CRE-#### = creative-only. Never mix them.
- Linking convention: a CRE (or ENG) ticket belongs to a roadmap project when its Parent field is that project's ENG epic. The agent may set a missing Parent at High confidence (jira-epic-sync section 4), never change an existing one, and never create epics. Epic creation needs Type of Request, R&D and Software Cap, which the owner supplies.
- Column D may hold N/A, "N/A (no creative/ENG)", or "-" (intentionally no epic) or be blank (flag).

## Slack
- Digest channel: #roadmap-digest, channel_id <DIGEST_CHANNEL_ID> (Roadmapper daily digests, run failures that stop a run, and the short Priorities Review notice; post-only, never a source). Owner decision 2026-12-07: digests moved back here from #retired-digest-channel.
- #retired-digest-channel (<RETIRED_CHANNEL_ID>) is NOT used any more. Never post there.
- Priorities takeaways channel: #priorities, channel_id <PRIORITIES_CHANNEL_ID> (private).
- Signal channels read by the roadmap sync (read-only): #priorities (<PRIORITIES_CHANNEL_ID>, private), #creative-priorities (<CREATIVE_CHANNEL_ID>, private), #eng-support (<ENG_SUPPORT_CHANNEL_ID>, public). Read by ID where listed. When looking a channel up by name, search with private channels included (channel types public_channel and private_channel); a public-only search will miss private channels like these two. The agent reads Slack as the connected user, so the user must be a member; the channel does not need to be public or have Claude added.
- Mention format: <@USERID|Full Name>

### People
Owner Name USER_ID_1; Teammate Name USER_ID_2; Teammate Name USER_ID_3 (and so on: one entry per person you may need to mention, as `Full Name SLACK_USER_ID`).
- This agent has no Slack user search tool. the external partner contacts are external partners: always write them as plain text and do not flag them as unresolved. Any other name not in this list: plain text, and list it in the review note. Never guess an ID.

## Meetings the agent reads (match by name pattern, not exact subject)
Listed names: Tech Standup, CE|PM Huddle, Roadmap Review, Priorities Review, ENG Refinement, Weekly Release Planning. A calendar event matches a listed name when its subject CONTAINS that name, ignoring case and extra spaces (so "Priorities Review" matches Priorities Review). Never match a subject containing "Prep". Never match a cancelled event. If a name matches more than one event on a day, use the one inside the expected time slot below, then the one that has a transcript. Ignore all other meetings. Extend the listed names only when the owner says so. Owner decision 2026-12-07: calendar series get renamed and re-booked, so never depend on an exact subject or a meeting ID.
- Priorities Review: Tuesday 4:00-4:30pm ET, Teams. Accept a start between 3:30pm and 5:00pm ET on a Tuesday.
- Refinement: Thursday.
- Weekly Release Planning: Thursday (added 2026-12-03).

## Tool call shapes (the agent platform tools are strict about argument types)
- Google Sheets get_spreadsheet: `fields` and `ranges` are JSON ARRAYS of strings, never a single string or a JSON-encoded string. Correct: fields = ["sheets.properties.sheetId", "sheets.properties.title"]. To read the named tables use fields = ["sheets.tables"]. Wrong: fields = "[\"sheets.properties.title\"]".
- Google Sheets get_values: spreadsheetId plus a range string such as "Q4.2026.Roadmap!A1:K200" (tab name, then !, then the range).
- Known issue (seen 2026-11-20): get_spreadsheet has rejected `fields` even when passed as an array. Do not loop on it. Fallback to find the live tab without it: build the expected tab name from today's date (Q<quarter>.<year>.Roadmap, for example Q4.2026.Roadmap; in the first 14 days of a quarter also try the new quarter's name), read its row 3 with get_values (range "<tab>!A3:K3") and confirm the headers match the columns above. For the Proposals and Changelog tabs, get_values on "Proposals!A1:A1" and "Changelog!A1:A1". If this fallback is used, say so in the review note ("tab list not verified; read expected tab by name").
- If a tool rejects arguments with "Invalid MCP arguments", fix the argument TYPE once and retry. If it still fails, report the exact error in the output and continue only with steps that do not depend on it. Never skip a check silently: say which check was skipped.
