# Foundation v0.1 — development draft

DRMS owns engineering knowledge, schemas, reference implementations and simulation. PCM owns project context and decisions. Mega Brain indexes relationships. WebForge is a separate experimental project, not an existing dependency.

## Rules
Logical First, Physical When Needed. Contract first; reuse before reinvention; evidence before optimization; accessible responsive UI; versioned snapshots; explicit human approval for promotion. Every mechanism must document inputs, outputs, invariants, complexity, limitations, tests and benchmark provenance.

## Workflow
feature/* → development → approved-development → main. No automatic promotion. Pages preview is planned, not configured. Public repository: never store secrets or private project snapshots.

## Integration boundary
Use plain serializable state and independent rendering modules. Future WebForge adapters should consume component descriptors and layout presets, not own simulation state. WebForge UX research belongs in its own project. Target touch, keyboard and pointer; prefer content and design choices over code. PCM and Mega Brain adapters remain pending.

## Roadmap
M0: responsive shell, animated identity, live bitfield lab, snapshot contract, tests and preview. M1: catalog and workspace editor. M2: measured benchmarks and trade-off calculator. M3: integrations. These milestones are proposed, not release commitments.
