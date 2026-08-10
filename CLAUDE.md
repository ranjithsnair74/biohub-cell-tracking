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
   - **2026-08-10 — concrete instance, BLOCKED.** User asked to build a
     sign-in website ("PATH", a partner-access tool for hospitals / health
     systems, ref: path.mdandersonapps.com) sourced from a live production
     view `PATH.v_Hospital_All_v2`. Not connected, not sampled, schema not
     pulled — hard rule 2 forbids touching a production/identifiable source
     until this question is answered. To unblock, user must supply: (a) the
     approval owner authorizing this use, (b) whether `v_Hospital_All_v2`
     contains PHI/direct identifiers or facility-level reference data only,
     (c) governing policy + deidentification standard. Compliant interim
     path: user supplies the schema as text, we build against a synthetic
     deidentified sample in `data/samples/`.

## Repo layout

- `CLAUDE.md` — this file (project memory)
- `.claude/agents/` — agent definitions
- `data/samples/` — deidentified sample data ONLY (see `data/samples/README.md`)

## Session log

- **2026-08-08** — Initial multi-agent structure created (4 agents, this
  memory file, `data/samples/` placeholder). No data touched, no business
  logic written. Blocked on the three open questions above.
- **2026-08-10** — User requested building the "PATH" partner-access
  website sourced from the live production view `PATH.v_Hospital_All_v2`
  (ref: path.mdandersonapps.com). STOPPED per hard rule 2: did not connect,
  sample, or read the schema from the live source. Recorded as a blocked
  instance under open question 3. Offered the compliant interim path
  (user-supplied schema → synthetic sample in `data/samples/`). Awaiting the
  three compliance answers before any real-data work proceeds.
