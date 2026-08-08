# biohub-cell-tracking — Project Memory

This file is the shared memory for every Claude Code session in this repo.
Read it fully before doing any work. Update the **Session log** and **Open
questions** sections at the end of each session so the next session picks up
where the last one stopped.

## Hard rules (non-negotiable)

1. **Never invent business logic.** The KPI formulas, metric definitions, and
   data schemas for this project come from the user, not from the model. If a
   task needs a formula or schema that is not written down in this file under
   "Confirmed definitions", STOP and ask the user for it. Do not guess, do not
   scaffold a "reasonable default", do not copy one from a similar project.
2. **Never run against real PHI.** Until the open compliance question below is
   settled, all analysis, tests, and pipelines run ONLY against deidentified
   sample data placed in `data/samples/`. Do not connect to, download, or
   accept paths to production or identifiable datasets — even read-only, even
   "just to check the schema". If a task requires real data, record it as
   blocked in the session log and tell the user why.
3. **Structure before execution.** New pipelines, dashboards, or agents are
   scaffolded and presented for the user's review before anything is run.

## Agent team

Specialized agents live in `.claude/agents/`. Delegate to them by name:

| Agent | File | Owns |
|---|---|---|
| growth | `.claude/agents/growth.md` | Growth metrics and KPI reporting (formulas must be user-confirmed) |
| market | `.claude/agents/market.md` | Market / competitive analysis and external context |
| data-quality | `.claude/agents/data-quality.md` | Schema validation, deidentification checks, sample-data integrity |
| grc | `.claude/agents/grc.md` | Governance, risk & compliance — gatekeeper for any data-access change |

Every agent inherits the hard rules above. The **grc** agent must sign off
before any change that widens data access, adds a data source, or touches
anything that could contain PHI.

## Confirmed definitions

_None yet. Nothing may be computed until the user supplies these._

- KPI formula(s): **NOT PROVIDED — ask the user**
- Dataset schema(s): **NOT PROVIDED — ask the user**

When the user provides a definition, record it here verbatim with the date.

## Open questions (blocking)

1. **KPI formula** — the exact formula(s) and their input fields. Required
   before the growth agent computes anything.
2. **Schemas** — column names, types, and keys for each dataset. Required
   before the data-quality agent writes any validation.
3. **Compliance question** — whether/how real PHI may ever be used in this
   repo (governing policy, deidentification standard, approval owner). Until
   answered, hard rule 2 stands: deidentified samples in `data/samples/` only.

## Repo layout

- `CLAUDE.md` — this file (project memory)
- `.claude/agents/` — agent definitions
- `data/samples/` — deidentified sample data ONLY (see `data/samples/README.md`)

## Session log

- **2026-08-08** — Initial multi-agent structure created (4 agents, this
  memory file, `data/samples/` placeholder). No data touched, no business
  logic written. Blocked on the three open questions above.
