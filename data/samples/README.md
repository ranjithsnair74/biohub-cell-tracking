# data/samples — deidentified sample data ONLY

This is the only directory in the repo that may contain data, and it may
contain **deidentified samples only**. See the hard rules in the root
`CLAUDE.md`.

Before any file placed here is used by other agents, the `data-quality`
agent must screen it for identifiers and the result must be recorded.
Real or potentially identifiable data (PHI) must never be committed here —
not temporarily, not "just the header row".
