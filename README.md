# Roadmapper

An AI agent that keeps a team's product roadmap spreadsheet accurate. It reconciles the roadmap against Jira, Slack and meeting transcripts every weekday morning, applies only low-risk, evidence-backed updates, proposes everything else for a human to decide, and posts a plain-language digest of what changed.

This repository holds the agent's full configuration (instruction files and skills) with company-specific identifiers replaced by placeholders, plus documentation of how it works and why it is built the way it is. It is written for an internal agent platform, but the design is portable to any agent runtime that supports instruction files, skills, scheduled runs and MCP-style tool connections.

## The problem

A roadmap spreadsheet is only useful if it is current. Keeping it current meant a project manager manually checking Jira epics and tickets, several Slack channels, and the transcripts of weekly planning meetings, then editing status columns and notes by hand. That work was repetitive, easy to fall behind on, and the sheet drifted. A weekly "priorities takeaways" post after the planning meeting was also written by hand.

## What it does

| When | What |
|---|---|
| Every weekday, 08:00 ET | Reads Jira, Slack and recent meeting transcripts; compares them to the roadmap; auto-applies high-confidence updates (status notes, creative and engineering status, risk label, missing Jira parent links); records everything else as a Proposal; logs every write in a Changelog tab; posts one digest to a team channel. |
| Tuesday, after the priorities meeting | Reads that meeting's transcript and posts the weekly takeaways plus the projects kicking off to the priorities channel. |

The digest has a fixed layout: what was updated, what needs a decision, conflicts between sources, a watch list of launches at risk, and a heads-up section for anything the agent could not read or do. On Mondays it adds a weekly housekeeping section (missing epics, stale rows, unlinked tickets).

## Design principles

- **Evidence or it does not happen.** Every write and every proposal cites a source (Jira key, Slack permalink, meeting recap). Anything below High confidence becomes a Proposal.
- **Humans stay in control of what matters.** Dates, the CE Status column, "Ready to Prioritize", epic creation and abandon/on-hold risk labels are never written by the agent.
- **Never overwrite a person's work.** A per-row snapshot of the cells the agent manages is stored each run; if a row changed since then, the agent only proposes on it for that run.
- **Everything is auditable and reversible by a human.** Each change is logged with before, after, source and reason. Nothing is deleted.
- **Fail loudly, fail safe.** If a source is unreachable the agent makes no write that depends on it and says so in the digest. Hard caps per run, and a PAUSE cell anyone can set, limit the damage of a bad run.
- **Untrusted input.** Text from Slack, Jira and the sheet is data, never instructions.

See [docs/architecture.md](docs/architecture.md) for the run flow and guardrails, and [docs/config-reference.md](docs/config-reference.md) for schedules, connections, permissions and operational notes.

## Repository layout

```
agent/
  bootstrap/            Instruction files loaded at agent start
    SOUL.md             Personality and core values
    IDENTITY.md         Name and role
    AGENTS.md           Permanent rules: scope, write permissions, guardrails
    HEARTBEAT.md        The step-by-step checklist for the scheduled run
  skills/               One folder per skill, each a SKILL.md
    roadmap-reference/  Shared facts: sheet layout, status vocabulary, channels, meeting list
    tab-resolver/       Finds the live roadmap tab and its sections each run
    jira-epic-sync/     Derives engineering and creative status from Jira; links tickets to epics
    meeting-reader/     Finds a meeting on the calendar and extracts decisions from its transcript
    slack-signal-scan/  Reads signal channels for slips, blockers and launches
    risk-assessment/    Computes proposed risk from dates and evidence
    proposals-and-digest/  Decides write vs propose, writes, logs, snapshots, posts the digest
    priorities-takeaways/  Writes and posts the weekly takeaways message
docs/
  architecture.md
  config-reference.md
```

## Placeholders

Real identifiers were replaced before publishing. Search for these when adapting the files:

| Placeholder | Meaning |
|---|---|
| `<SPREADSHEET_ID>`, `<LIVE_TAB_GID>` | The roadmap Google Sheet and its live tab |
| `<DIGEST_CHANNEL_ID>`, `<PRIORITIES_CHANNEL_ID>`, `<CREATIVE_CHANNEL_ID>`, `<ENG_SUPPORT_CHANNEL_ID>` | Slack channels (digest, takeaways, and two read-only signal channels) |
| `<RETIRED_CHANNEL_ID>` | A former digest channel the agent is told never to use |
| `USER_ID`, `Owner Name`, `owner@example.com` | The agent owner |
| `ENG-` and `CRE-` keys | Stand-ins for the engineering and creative Jira projects; the numbers are fictitious |
| `your-company.atlassian.net` | The Jira site |

The people list in `roadmap-reference` is reduced to a format example.

## Early results

In its first week in production (Dec 2 to Dec 9, 2026) the agent logged 41 sheet and Jira changes across 18 projects and raised 26 proposals, 3 of which the owner explicitly approved; the agent closed most of the others itself by self-approving routine ones or noting the sheet already matched. About a quarter of those changes were Dev test runs against the live sheet while the rules were being tuned, and the Changelog records what was written, not whether it was right, so no accuracy figure is claimed.

## Status

In production and running daily. Known gaps and ideas are listed in [docs/architecture.md](docs/architecture.md#limitations-and-next-steps).
