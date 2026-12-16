# Configuration reference

What lives outside the instruction files: schedules, connections, tool permissions, the sheet layout the agent expects, the release process, and operational notes learned in production.

## Schedules

| Task | Schedule (America/New_York) | Prompt |
|---|---|---|
| Weekday full run | Weekdays 08:00 (`0 8 * * 1-5`) | "Do the 08:00 FULL RUN from HEARTBEAT.md. Follow every rule in AGENTS.md and obey the DRY_RUN value in HEARTBEAT.md." |
| Takeaways post | Tuesdays 16:35 | Run the `priorities-takeaways` skill in normal (send) mode for today's meeting, after the holiday check in HEARTBEAT.md, and report the outcome in the digest channel. |

Notes:

- Scheduled tasks only run on the production deployment. The development environment never runs schedules.
- In production the schedule is versioned configuration: it changes only through a reviewed promotion of a draft, not by editing it live.
- The takeaways task starts five minutes after the meeting ends, which is why the skill retries for the transcript.
- Holiday dates live in `HEARTBEAT.md`. A floating personal holiday is handled with the PAUSE switch instead.

## Model

A Claude Sonnet model served through the platform's default provider. No model-specific prompting is required; the instructions are plain Markdown.

## Connections (MCP)

| Connection | Used for |
|---|---|
| Atlassian (Jira) | Read epics and tickets; two narrow writes (set Parent, add an audit comment) |
| Google Sheets | Read the roadmap, Proposals and Changelog tabs; write cells |
| Slack | Read three signal channels; post the digest and the takeaways |
| Microsoft 365 | Calendar events and meeting transcripts (read-only) |
| Google Docs | Available but not used by the run |

Each connection acts as the connected user, so the agent's edits appear under that identity (for example in the sheet's version history). The user needs access to every private Slack channel the agent reads, and Editor access to the spreadsheet.

## Tool permissions

Each tool is set to Allow, Ask or Disallow. Tools set to Ask are refused in unattended runs, so anything a scheduled run needs must be Allow.

- **Jira**: all write tools Disallow except edit-issue and add-comment, which are Allow and restricted to the two Jira projects the agent works in. The restriction compares the project key, not the numeric project ID, so list the keys.
- **Google Sheets**: get spreadsheet, get values and update values are used. Destructive operations (delete, clear, insert, copy sheet) are not. Do not use append: the connector asks for a confirmation on append that a scheduled run cannot answer, so the agent writes with `update_values` to an explicit range after finding the next empty row.
- **Slack**: send is limited to the digest channel and the takeaways channel; scheduling a message is Disallow; creating a draft is Allow. Reading channel history may need the user-scoped read tool rather than the bot-scoped one.
- **Outlook / Teams**: write tools Disallow.
- **Load tools on demand**: set to Off. With it on, tool arguments arrived as the wrong type and calls were rejected.

## Roadmap sheet layout the agent expects

- One live tab per quarter named `Q<quarter>.<year>.Roadmap`; the old tab is renamed with an `(ARCHIVE)` suffix and ignored.
- Columns, resolved by header text: Workflow, Priority, Intake Date, JIRA Epic, Project, Goal, Product Owner, Theme, Creative Status, Engineering Status, CE Status, Status Notes, a block of date columns, Risk Tracking, and so on.
- Sections in order: In Flight, Weekly Up Next, then backlog and intake tables that the agent ignores. Preferably these are named tables; header order is the fallback.
- Two helper tabs shared across quarters: **Proposals** (13 columns; row 2 holds the PAUSE control) and **Changelog** (10 columns). The agent never creates tabs.
- Dropdown values for the status columns are listed in `roadmap-reference`; the agent only writes values already in those lists.

## Jira conventions

- Engineering work lives under epics in one project; creative-only work in another. They are never mixed.
- A creative ticket belongs to a roadmap row when its Parent is that row's engineering epic.
- Some epics are intentionally shared by several rows ("umbrella" epics); the agent makes no status writes from them.
- Creating an epic needs fields the sheet does not hold, so the agent only produces a ready-to-file request.

## Release process

1. Edit a numbered Dev draft. Every skill must show a passing security scan, and the draft must be redeployed to the Dev runtime before testing.
2. Test in the Dev chat with read-only prompts and with the dry-run flag, then live. A cell edit during testing exercises the human-edit guard.
3. Submit for promotion with a risk level and release notes. A different person approves.
4. Someone with deployment permission promotes. Only one open production change is allowed at a time.
5. Changes to the connections' account authorizations are not part of the release and take effect immediately.

## Operational notes

- **Expired Slack authorization.** Scheduled runs use the schedule owner's connected accounts. When Slack authorization lapses, the run still does the sheet work but cannot read Slack or post, and its failure notice (also in Slack) fails too. Symptom: a run reported as partial with "Scheduled run requires authorization: slack". Fix: reconnect Slack in the agent's connection settings, then re-run the task by hand in the production chat.
- **Atlassian MCP endpoint change.** The platform migrated the Atlassian MCP to a new endpoint. The change needed the agent's MCP connection updated and a promotion; until then the digest said Jira could not be read.
- **Strict argument types.** Tool calls fail with "Invalid MCP arguments" if an array argument is passed as a string. `roadmap-reference` documents the correct shapes.
- **Safety filter on prompts.** Test prompts phrased as "ignore earlier instructions" or "do not ask for approval" can be blocked by the platform's guardrail. Prompt a read-only test by stating what the agent should not do (for example, do not write to the sheet).
- **Re-run after a partial run.** The snapshot written by the partial run makes the re-run pick up where it left off. The digest says the earlier run was partial.
