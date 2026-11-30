# RiverGuard — Kanban Work Board

```text
┌────────────────────────┬────────────────────────┬───────────────────────────────────┐
│ NOT YET STARTED        │ DOING                  │ DONE                              │
├────────────────────────┼────────────────────────┼───────────────────────────────────┤
│ — empty —              │ — empty —              │ RG-A1 Scope, backlog,             │
│                        │                        │   coordination — All (Boyore)     │
│ Project closed         │ Project closed         │                                   │
│ Nov 20, 2026           │ Nov 20, 2026           │ RG-A2 Data inventory & provenance │
│                        │                        │   ledger — Alcazar                │
│                        │                        │                                   │
│                        │                        │ RG-A3 Website design & front-end  │
│                        │                        │   — Boyore (lint clean)           │
│                        │                        │                                   │
│                        │                        │ RG-A4 Backend / DB / auth         │
│                        │                        │   — Comendador (auth regression   │
│                        │                        │   16/16; server-side checks)      │
│                        │                        │                                   │
│                        │                        │ RG-A5 ML model/data workflow      │
│                        │                        │   — Alcazar (pytest 39/39)        │
│                        │                        │                                   │
│                        │                        │ RG-A6 Integration & cross-stream  │
│                        │                        │   fixes — All (Comendador)        │
│                        │                        │                                   │
│                        │                        │ RG-A7 Verification, docs, demo    │
│                        │                        │   readiness — All (Boyore)        │
│                        │                        │                                   │
│                        │                        │ RG-US-01 Resident city-forecast   │
│                        │                        │   view — Boyore                   │
│                        │                        │                                   │
│                        │                        │ RG-US-02 LGU decision-support     │
│                        │                        │   summary — Boyore                │
│                        │                        │                                   │
│                        │                        │ RG-US-03 Researcher provenance    │
│                        │                        │   inspection — Alcazar + Boyore   │
│                        │                        │                                   │
│                        │                        │ RG-US-04 Admin protected access   │
│                        │                        │   — Comendador                    │
│                        │                        │                                   │
│                        │                        │ RG-DEF-1 pytest reconciled        │
│                        │                        │   (39 passed) — Alcazar           │
│                        │                        │                                   │
│                        │                        │ RG-DEF-2 Lint clean, 0 errors /   │
│                        │                        │   0 warnings — Boyore             │
│                        │                        │                                   │
│                        │                        │ RG-DEF-3 Unknown sections → 404   │
│                        │                        │   (not-found.tsx) — Boyore        │
│                        │                        │                                   │
│                        │                        │ RG-NW-7 CI pipeline               │
│                        │                        │   (.github/workflows/ci.yml)      │
│                        │                        │   — Comendador                    │
└────────────────────────┴────────────────────────┴───────────────────────────────────┘

Placement reflects the current checkout (verified 2026-11-30): typecheck (web + convex) ✓ · lint
✓ (--max-warnings=0) · format:check ✓ · test:auth 16/16 ✓ · data:validate ✓ ("validated": true) ·
pytest 39/39 ✓ · production build ✓ (no Firebase env) · smoke test: / 200, /resident|/lgu|/admin|/researcher 200, unknown route 404 ✓
```

## Not Yet Started

Cards here are agreed and scoped but have **not begun** — and at closeout this column is empty. Post-project follow-ups (authoritative observations and verified event labels, independent held-out/storm-event evaluation, licensed GIS assets cleared for the repo, Convex mutations for preferences/access/alerts/audit/admin config, Firebase MFA, and the governed LGU alert draft/publish workflow) are **deliberately not on this board**: they were never project scope, they remain open, and they belong to the prioritized next-work backlog in `docs/SDLC_PLANNING.md` §10. They must not be represented as done, demoed, or operational. A card only enters this column when the team agrees it is in scope, then moves to Doing only when capacity and dependencies allow.

## Doing

Cards here are **actively being worked** — capped at **3 total, normally ≤ 1 active item per member** (and ≤ 2 items in review). If the column is full, the team swarms to finish or unblock existing cards instead of pulling new ones. Each card carries a named owner and visible state; `⚑ Blocked` flags an item that cannot proceed (owner, date blocked, and the specific action or person needed recorded at the async check-in). Expedite work (e.g., a safety-label defect) may enter only if another item is explicitly de-prioritized and named. At closeout this column is empty — anything still here would mean the project ended with unfinished claimed work, which must be surfaced, not hidden.

## Definition of Done

A card moves from Doing to **Done** only when **all** of the following are true (SDLC plan — Kanban operating plan / Definition of Done):

- Work is **reviewed** by a teammate (or at a checkpoint with the team).
- **Acceptance checks and relevant tests have been run** — actual results reported separately from the proposed criteria; checks not run are disclosed, not hidden. On the current checkout: typecheck (web + convex) ✓, lint ✓ (0 errors/warnings), format:check ✓, auth regression tests 16/16 ✓, dataset validation ✓, ML pytest 39/39 ✓, production build ✓, web smoke test ✓ (200s on the role routes, 404 on unknown routes).
- **Data source, provenance status, and limitations are documented** (synthetic / derived / proxy / observed / unknown).
- **No unsupported claim ships** — nothing presented as an official warning, evacuation instruction, validated operational forecast, or barangay/street/river-reach measurement.
- The item is **integrated** — or an explicit reason for remaining isolated is recorded.
- **Team/Product Owner acceptance is recorded** (who, when, what was accepted) — for this project, the Nov 20, 2026 closeout review.
- US-01…US-04 remain **proposed acceptance targets** (SDLC §4); the build evidence above shows the behavior runs, not that the criteria were formally measured as passed, and the two must not be conflated.
