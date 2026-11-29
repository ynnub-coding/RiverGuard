# RiverGuard — Software Project Management Plan

**Course:** CMSC 309 — Software Engineering 1 · First Semester AY 2026–2027  
**Institution:** Laguna State Polytechnic University · College of Computer Studies  
**Project title:** RiverGuard — Explainable Flood Forecasting and Hydrological Risk Assessment  
**Team / section:** Group 1 · BSCS 3IS1  
**Submission date:** December 1, 2026  
**Instructor:** __________________________________________  
**Project period used for schedule:** October 30–November 20, 2026  
**Planning basis:** Repository creation date, user-provided development end date, and available project artifacts. The checkout history is shallow, so individual activity dates below are a practical schedule reconstruction, not a claim that every task's exact completion date is verified.

| Team member | Assigned role / responsibility |
|---|---|
| **Alcazar, John Alex, B.** | Machine Learning Model Development |
| **Boyore, Alezer S.** | Website Design and Development |
| **Comendador, Jay Justine R.** | Backend, Database and Authentication |

## Executive summary and selected SDLC

**Selected approach: Kanban.** RiverGuard will use a visual, pull-based workflow with explicit work policies, work-in-progress (WIP) limits, regular replenishment/review, and short feedback loops. It is a process method for managing software work—not a programming language, web framework, or technology stack.

Kanban suits this three-member team because each member has a distinct specialist workstream, while model development, website work, and backend services must still integrate. A shared board makes dependencies and blocked work visible, allows work to be reprioritized when data or technical findings change, and avoids sprint-planning/commitment overhead. Scrum does not formally require a larger team; the choice here is about keeping coordination lightweight and allowing work to flow continuously in a small team.

### Kanban operating plan

- **Board:** Backlog → Ready → In Progress → Integration/Review → Done; show blocked items explicitly.
- **WIP limits:** In Progress: **3 items total** (normally no more than one active item per member); Integration/Review: **2 items**. Swarm on integration or unblock a teammate before pulling more work.
- **Cadence:** Brief asynchronous check-in on active workdays; weekly replenishment and risk review; review the delivered increment at each project checkpoint; record blockers and decisions. These are lightweight Kanban cadences, not fixed sprints.
- **Pull policy:** A member pulls the highest-priority Ready item when capacity is available and dependencies are satisfied. Urgent work requires the team to explicitly reprioritize another item.
- **Definition of Ready:** Clear user/value statement, acceptance checks, owner, estimate, dependencies, and data/safety caveats.
- **Definition of Done:** Reviewed; acceptance checks and relevant tests run; data source and limitations documented; no unsupported spatial or operational claim; integrated or an explicit reason for remaining isolated; Product Owner/team acceptance recorded.
- **Flow measures:** Work-item throughput, cycle time from In Progress to Done, and blocked days. These help identify bottlenecks; they are not individual performance scores.

| Kanban phase / checkpoint | Planned project activity | Expected output / review |
|---|---|---|
| 1. Discover and prioritize | Agree on problem, users, scope, data status, high-priority stories, and safety boundary | Prioritized Ready queue, scope and assumptions, data/provenance gaps |
| 2. Build in flow | Pull ML, website, and backend tasks within WIP limits; demonstrate vertical slices | Reusable model/data workflow, user-facing pages, backend/auth/database increments |
| 3. Integrate and verify | Resolve dependencies, test end-to-end paths, inspect data labels and authorization | Integrated local demonstration, test/defect record, unavailable/error states |
| 4. Review and close | Review evidence, finalize documentation and presentation, identify follow-up work | Project report, demo, known limitations, prioritized next-work backlog |

## 1. Introduction and background

### 1.1 Background of the problem

Flood preparedness involves rainfall, water levels, local geography, and flood-event information. These inputs can come from different sources and vary in coverage and reliability. A city-wide risk summary can also obscure the difference between measured observations and estimated or derived values. RiverGuard explores how a web application and machine-learning workflow can organize and present these data for research and demonstration in the National Capital Region (NCR).

The project repository documents a local research prototype with initial development-data coverage in Quezon City, Marikina, Manila, and Pasig. It also documents synthetic and ERA5-derived rainfall, derived water-level and soil-moisture values, and proxy flood labels. The available material does not establish verified station-level observations and authoritative event labels across the study area. Therefore, project outputs and model metrics must be described as development/pipeline results, not real-world flood-prediction performance. City-level results must not be represented as barangay-level measurements.

### 1.2 Proposed software solution and intended users

RiverGuard is a local, explainable flood-risk research prototype. Its proposed solution combines data validation and ML model development with a website for viewing city-level forecast summaries, maps, and limitations. The intended users are residents exploring an illustrative summary, LGU operators reviewing decision-support information, researchers inspecting data provenance and model behavior, and administrators managing user access.

RiverGuard is **not** an official warning or evacuation system. It does not replace PAGASA advisories, LGU procedures, professional hydrological assessments, or official evacuation instructions. No public deployment or operational warning use is included in this plan.

### 1.3 Project scope and boundaries

| In scope | Out of scope |
|---|---|
| Local academic demonstrator using the current four-city development scope | Public production deployment or public ML inference service |
| Data preparation, validation, model development, and transparent limitations | Claiming operationally validated NCR flood-prediction accuracy |
| Website design and city-level forecast/map presentation | Barangay-, street-, or river-reach-level claims unsupported by data |
| Backend, database, and role-based authentication workflows | Production sensor/IoT infrastructure or continuous automated ingestion |
| Integration, functional checks, and documentation | Official warnings, evacuation orders, or autonomous public alerts |
| Only GIS assets whose provenance and suitability are established | Unverified GIS overlays or fabricated high-resolution hazard surfaces |

## 2. Statement of objectives

**General objective:** Develop and document a locally demonstrable RiverGuard prototype that connects a transparent ML workflow, a usable city-level website, and a secured backend while clearly communicating data and model limitations.

**Specific measurable objectives:**

1. Prepare a reproducible data/model workflow that validates the required input schema and records the provenance or unknown status of every model input used in the demonstration.
2. Provide a website that lets users select a supported city and forecast period, displays the corresponding available result, and clearly labels missing data and illustrative/model limitations.
3. Implement backend persistence and authentication/authorization so that account roles and protected operations are enforced by server-side checks, not only by the user interface.
4. Integrate the ML, website, and backend workstreams into a local end-to-end demonstration and document the result, known defects, and next steps by **November 20, 2026**.
5. For the proposed acceptance test, achieve at least **90% pass rate on the agreed high-priority checks** and a **p95 response/render target of 3 seconds** under the defined local test conditions; report actual results separately and disclose any checks not run.

## 3. Software development model / framework

**Selected model/framework:** Kanban software development method, supported by continuous integration checkpoints and a defined Definition of Done.

**Reason for selection:** Three members are responsible for specialized, interdependent work: ML model development, website design/development, and backend/database/authentication. Kanban gives the team one visible queue and makes handoffs and blockers explicit. It supports continuous reprioritization as data and model findings emerge, without forcing a sprint commitment when work is uncertain. WIP limits discourage starting more work than three people can integrate. Weekly replenishment/review retains planning and feedback without a heavy ceremony schedule. Kanban is chosen for team fit and project uncertainty, not because Scrum has a minimum team size; Scrum can also be used by small teams.

| Phase / practice | Planned project activity | Expected output |
|---|---|---|
| Discover and prioritize | Set target users, scope, constraints, available data, and work-item priority | Prioritized backlog and documented assumptions |
| Pull and develop | Members pull Ready tasks within WIP limits and work in specialist streams | Small reviewable ML, website, and backend increments |
| Integrate and inspect | Integrate dependencies; run acceptance, functional, and security checks; expose blockers | Integrated local demo, test record, issue list |
| Review and adapt | Weekly board/risk review; reprioritize from evidence and stakeholder feedback | Updated priorities, mitigations, and flow improvement actions |
| Close and hand off | Confirm status, known limitations, documentation, and next work | Completed project documentation and presentation package |

## 4. User stories and acceptance criteria

The criteria below are **proposed and verifiable acceptance targets**; they do not claim that each test was run or passed. Performance tests use the local development setup, a seeded four-city dataset, a current supported browser, and up to 10 simulated concurrent sessions where applicable.

### User Story US-01 — Resident: view a city-level forecast

**As a resident, I want to select a supported city and forecast day, so that I can inspect an illustrative risk summary and understand its limitations.**  
**Priority:** High · **Related objective:** 2

| Category | Acceptance criterion |
|---|---|
| Functionality | Given a supported city and an available seeded forecast, when the user selects a city and day, then the website and map show the same selected period and the available risk label, rainfall, and water-level proxy. The proxy and development-data caveat are labeled. When no forecast is available, the page shows an explicit unavailable state and does not invent a value. |
| Usability | A first-time participant can select a city and day and locate the limitations notice within 3 minutes without help; controls have visible labels and keyboard focus. |
| Performance | Under the stated local setup with up to 10 simulated sessions, 95% of 30 city/day selection interactions update the displayed result within 3 seconds. |

### User Story US-02 — LGU operator: inspect a decision-support summary

**As an LGU operator, I want to review the city summary and its source/limitations, so that I can explore the prototype without mistaking it for an official warning.**  
**Priority:** High · **Related objective:** 2

| Category | Acceptance criterion |
|---|---|
| Functionality | Given an approved LGU account, when the operator opens the summary, then the supported location, forecast period, source/freshness where available, and non-operational disclaimer are visible. A user without the required role cannot access protected LGU functionality. |
| Usability | In a moderated task, at least 4 of 5 participants can identify the selected location, forecast period, and non-official status within 2 minutes. If fewer participants are available, report the sample size and treat findings as preliminary. |
| Performance | On the stated local setup, the summary reaches a usable rendered state within 3 seconds at p95 over 30 page loads. |

### User Story US-03 — Researcher: inspect model inputs and provenance

**As a researcher, I want to inspect the input-source and evaluation notes, so that I can distinguish observed data from synthetic, derived, or proxy values.**  
**Priority:** High · **Related objective:** 1

| Category | Acceptance criterion |
|---|---|
| Functionality | Given a dataset used by the model, when the researcher opens the data/provenance information, then each included input has a documented source/status or an explicit unknown marker, the evaluation split is stated, and synthetic/derived/proxy values are visibly distinguished. |
| Usability | A researcher can locate the source/status for rainfall, water level, and flood label within 2 minutes using the interface or linked documentation, with a concise legend for terms. |
| Performance | On the stated local setup, 95% of 30 provenance-panel opens complete within 2 seconds. |

### User Story US-04 — Administrator: manage protected access

**As an administrator, I want to review and control account access, so that privileged workspaces and backend operations are not granted by a client-side role choice alone.**  
**Priority:** High · **Related objective:** 3

| Category | Acceptance criterion |
|---|---|
| Functionality | Given a non-admin account, when it attempts an admin-only operation or self-assigns an administrator role, then the server rejects the operation. Given an authorized account, the permitted action completes and the resulting status is reported accurately. |
| Usability | An administrator can identify the account, current status, and available access action in a walkthrough without an undocumented step. |
| Performance | With 10 seeded development accounts, 95% of 30 authorized or rejected access actions return a clear result within 2 seconds, excluding external email delivery. |

## 5. Project schedule using a Gantt chart

**Assumed start date:** October 30, 2026 (repository creation date)  
**Development end date:** November 20, 2026 (as specified by the project team)  
**Elapsed period:** 22 calendar days, grouped into three working weeks plus the final review day. The Git checkout is shallow; phase ranges are a schedule reconstruction from the project period and available artifacts, not exact per-task commit dates.

| ID / activity | Owner | Duration | Predecessor | Dates / periods |
|---|---|---:|---|---|
| A1 Scope, user needs, and project coordination | All; Boyore coordinates website/user needs | 2 days | — | Oct 30–31 (P1) |
| A2 Data inventory, provenance, and ML requirements | Alcazar; Comendador supports data/backend contract | 5 days | A1 (overlap after initial scope) | Nov 1–5 (P1) |
| A3 Website design and front-end development | Boyore | 15 days | A1; use backend contract as it becomes Ready | Oct 30–Nov 13 (P1–P3) |
| A4 Backend, database, and authentication development | Comendador | 15 days | A1; coordinate interface contract with A3 | Oct 30–Nov 13 (P1–P3) |
| A5 ML model/data workflow development | Alcazar | 10 days | A2 | Nov 6–15 (P2–P3) |
| A6 Integration and cross-stream fixes | All; Comendador coordinates integration | 3 days | A3, A4, A5 increments | Nov 16–18 (P3) |
| A7 Verification, documentation, and demo readiness | All; Boyore compiles presentation, each validates own stream | 2 days | A6 | Nov 19–20 (P3–P4) |

**Gantt key:** ■ scheduled activity; P1 = Oct 30–Nov 5; P2 = Nov 6–12; P3 = Nov 13–19; P4 = Nov 20.

```text
Activity  P1  P2  P3  P4
A1        ■   ·   ·   ·
A2        ■   ·   ·   ·
A3        ■   ■   ■   ·
A4        ■   ■   ■   ·
A5        ·   ■   ■   ·
A6        ·   ·   ■   ·
A7        ·   ·   ■   ■
```

**Milestones:** Oct 31 — scope and initial backlog; Nov 5 — data/requirements checkpoint; Nov 12 — first integrated handoff checkpoint; Nov 18 — integrated local demo; Nov 20 — verification/status review and documentation closeout. Dates describe the schedule baseline; reported implementation status should be distinguished from planned acceptance criteria.

## 6. Team work breakdown structure (WBS)

**WBS hierarchy:** 1.0 RiverGuard academic software project → 1.1 requirements and coordination → 1.2 data and ML workflow → 1.3 website design and development → 1.4 backend/database/authentication → 1.5 integration and verification → 1.6 documentation and presentation.

| WBS code | Work package / deliverable | Assigned member | Responsibility / output |
|---|---|---|---|
| 1.1 | Scope, user needs, backlog, and coordination | All; Boyore coordinates | Agree requirements and priorities; maintain shared board and stakeholder-facing website needs |
| 1.2 | Data review, ML model development, and model notes | Alcazar, John Alex, B. | Prepare model workflow; document input provenance, evaluation method, and limitations |
| 1.3 | Website design, screens, and client-side integration | Boyore, Alezer S. | Design/build website; connect UI to service contracts; show unavailable/error states and caveats |
| 1.4 | Backend, database, and authentication | Comendador, Jay Justine R. | Implement data persistence, role checks, API/service contracts, and authentication flows |
| 1.5 | Integration, verification, and defect tracking | All; stream owner fixes each defect | Exercise end-to-end flows; record pass/fail evidence and blockers; verify access controls and data labels |
| 1.6 | Final documentation, demo, and handoff backlog | All; Boyore compiles, each reviews own section | Complete project report, demo narrative, limitations, and prioritized next steps |

**Responsibility model:** Each specialist owns implementation and first-line testing in their assigned stream. Cross-stream integration is shared. Every member reviews the final report and demo; the named compiler is not the sole owner of other members’ technical claims.

## 7. Resource management and resource histogram

### 7.1 Resource allocation

| Resource | Quantity / availability | Usage / purpose | Assigned period |
|---|---|---|---|
| Student team | 3 members; part-time availability, planned up to 3 focused person-days per member per full week | ML, website, backend, integration, tests, documentation | Oct 30–Nov 20 |
| Development computers | 3 existing computers, subject to member availability | Local development, test, and presentation | Entire period |
| Repository and development data | Existing source repository and available development data; provenance caveats apply | Source control, model/UI/backend development and repeatable demo | Entire period |
| Software/tooling | Existing editor, Git, browser, and available free/student tools | Development, collaboration, and review | Entire period; no paid subscription assumed |
| Backend/weather services | Development configuration and free-tier quotas to be verified | Backend storage and any explicitly requested external forecast input | As required; avoid production use |
| Internet and mobile data | Existing connections; small incremental allowance budgeted | Research, coordination, repository access, and demo preparation | Entire period |
| Review participants | Target five if available and with consent | Formative review of comprehension/usability; no sensitive information collected | Before closeout; disclose actual sample size |

### 7.2 Resource histogram

**Unit:** focused person-days (PD), with 1 PD = 4 hours. Availability assumes each of the three members can contribute up to 3 PD in a full project week (9 PD/week total), and up to 1 PD each on the final review day (3 PD total). These are planning assumptions, not verified timesheets.

| Resource demand (PD) | P1 Oct 30–Nov 5 | P2 Nov 6–12 | P3 Nov 13–19 | P4 Nov 20 | Total |
|---|---:|---:|---:|---:|---:|
| Planned team demand | 6 | 8 | 8 | 2 | **24** |
| Available capacity | 9 | 9 | 9 | 3 | **30** |

```text
Scale: one block ≈ one focused person-day; planned / available.
P1  ██████···     6 / 9 PD
P2  ████████·     8 / 9 PD
P3  ████████·     8 / 9 PD
P4  ██·           2 / 3 PD
```

**Interpretation:** P2 and P3 are the highest-demand periods because model, website, and backend work overlap before integration. The plan leaves some capacity for blockers, but specialist dependencies can still delay integration even when total hours are available. Use the Kanban WIP limit, pair on cross-stream contracts, and move lower-priority polish behind integration and verification. If a member is unavailable, reduce scope rather than omit security checks or data limitations. The total estimated effort is 24 PD (96 focused hours); it is a planning estimate, not a time record.

## 8. Risk register and mitigation plan

Scales: Probability (P) and Impact (I) are 1–5; 1 = very unlikely/negligible and 5 = very likely/severe. Score = P × I. Ratings are planning judgments and should be reviewed at each weekly checkpoint.

| ID / risk | P | I | Score | Owner | Mitigation / contingency |
|---|---:|---:|---:|---|---|
| R1 Data sources or proxy labels are inadequate for defensible flood-model evaluation | 4 | 5 | **20 Critical** | Alcazar | Track source/status per input; separate synthetic, derived, and observed values; keep chronological evaluation; label metrics as pipeline validation. If verified observations are unavailable, do not claim operational predictive skill. |
| R2 ML, website, and backend integration is delayed by handoffs or incompatible contracts | 3 | 4 | **12 High** | Comendador, with Boyore and Alcazar | Agree API/data contracts early; use small integration checkpoints; flag blocked items; use fixtures when a service is unavailable. If blocked, demo only the verified slices and disclose limitations. |
| R3 Three-person capacity or schedule availability is insufficient | 3 | 4 | **12 High** | All; weekly coordination by Boyore | Limit WIP, review blocked days and priorities weekly, protect high-priority acceptance/security checks. If behind, defer visual polish and optional features; do not conceal incomplete work. |
| R4 User mistakes illustrative output for an official warning or validated forecast | 2 | 5 | **10 High** | Boyore; Alcazar validates model claims | Keep disclaimers and source/freshness labels visible; test comprehension; avoid public-warning language. If misunderstanding persists, relabel or remove the affected display before demonstration. |
| R5 Authentication or authorization permits an unintended privileged action | 2 | 5 | **10 High** | Comendador | Enforce checks server-side; test denied as well as allowed paths; keep credentials out of source control. If a weakness is found, disable the affected route/demo flow until corrected and document the limitation. |
| R6 Map or external service fails during local demonstration | 3 | 3 | **9 High** | Boyore; Comendador supports backend | Test the presentation setup; provide a labeled local fixture or unavailable state; do not fabricate live data or silently substitute stale output. |

**Top-priority risk:** R1 (score 20) is the top risk because a model can produce convincing output from synthetic or proxy data without demonstrating real-world predictive ability. The mitigation is to retain a clear research/pipeline label and defer operational claims until authoritative observations and event labels are available and independently validated.

## 9. Estimated budgetary requirements

These are **planning estimates in Philippine pesos (₱)**, not actual expenses or supplier quotations. Labor and existing-computer use are shown as imputed resource costs; they may not represent cash payments. Rates and quantities should be confirmed by the team and instructor.

| Budget item | Qty | Unit | Unit cost (₱) | Subtotal (₱) | Assumption |
|---|---:|---|---:|---:|---|
| Imputed student labor | 96 | focused hour | 150 | 14,400 | 24 PD × 4 hours/PD; illustrative student-project rate, not a salary commitment |
| Incremental internet/mobile data | 3 | member-month | 300 | 900 | Three members × approximately one month of project use |
| Local transport for team checkpoints | 6 | round-trip | 120 | 720 | Three members × two in-person checkpoints; reduce to ₱0 if meetings are online |
| Printing and binding | 3 | copy | 300 | 900 | Three presentation/submission copies; verify actual course requirement |
| Existing-computer use allocation | 3 | device-month | 500 | 1,500 | Three existing computers for approximately one month; no new purchase |
| Development services and collaboration tools | 1 | project allowance | 0 | 0 | Assumes free/student tiers and available quotas are sufficient; verify provider terms |
| **Direct cost subtotal** |  |  |  | **18,420** | Includes imputed labor and equipment allocation |
| **Contingency (10%)** |  |  |  | **1,842** | For price variance/incidental materials; not spending authorization |
| **TOTAL ESTIMATED PROJECT VALUE** |  |  |  | **₱20,262** | Cash cost can be lower if imputed labor/equipment are excluded |

**Calculation:** Subtotal = quantity × unit cost. Direct costs = ₱14,400 + ₱900 + ₱720 + ₱900 + ₱1,500 + ₱0 = **₱18,420**. Contingency = 10% × ₱18,420 = **₱1,842**. Total estimated value = **₱20,262**. The ₱0 service estimate is conditional on free-tier terms/quotas being adequate; any paid use requires approval and a revised estimate.

## 10. Conclusion and references

### 10.1 Conclusion

Kanban is an appropriate SDLC approach for RiverGuard’s three-person specialist team and short development period. Its visual workflow, pull policy, WIP limits, and regular reviews support parallel ML, website, and backend work while making integration dependencies visible. The project is feasible as a local academic demonstrator, provided outputs remain clearly labeled and the team reports actual test results separately from proposed criteria.

The project’s principal limitation is data validity: current synthetic, derived, and proxy data cannot establish operational flood-prediction performance. Next steps should prioritize authoritative, geographically attributable rainfall and gauge observations, reliable event labels, independent evaluation, and stakeholder review. RiverGuard must not be presented as an official warning service or used to replace government advisories or evacuation instructions.

### 10.2 References

1. Laguna State Polytechnic University, College of Computer Studies. *Final Software Project in CMSC 309 — Software Engineering 1: Documentation Template and Presentation Guidelines*, First Semester AY 2026–2027. Course template supplied for this project.
2. Kanban Guides. *The Kanban Guide*, May 2020. https://kanbanguides.org/ (principles of visualizing work, limiting WIP, and managing flow).
3. RiverGuard project repository. `README.md` — project scope, local execution, supported roles, data caveats, and safety boundary.
4. RiverGuard project repository. `docs/plan/MASTER_PLAN_ROADMAP.md` and `docs/data-sources.md` — project phases and data-provenance limitations.
5. RiverGuard project repository. `docs/report/defense-readiness-2026-11-20.md` and other dated `docs/report/*2026-11-20.md` — status and technical findings recorded through November 20, 2026.
6. GitHub repository metadata: `ynnub-coding/RiverGuard`, created October 30, 2026. Schedule period ends November 20, 2026, per the project team. Detailed week allocation is a reconstruction because the available checkout contains shallow Git history.
7. Team capacity, acceptance targets, participant count, duration, and budget rates in this plan are estimates for academic planning, not verified measurements or quotations.

### 10.3 Presentation plan (10–15 minutes including questions)

| Segment | Time | Speaker(s) | Coverage |
|---|---:|---|---|
| Project background, users, scope, objectives | 2 min | Boyore | Need, intended users, boundaries, measurable objectives |
| Kanban selection and user stories | 3 min | All | Why Kanban for three members; board/WIP; acceptance examples |
| Schedule, WBS, and resource histogram | 3 min | All | Oct 30–Nov 20 timeline; role ownership; workload peaks |
| Risks, budget, and conclusion | 2 min | Comendador + Alcazar | Data/safety risk, security, estimate assumptions, feasibility |
| Questions and answers | 2–5 min | All | Respond accurately; distinguish proposed criteria from verified outcomes |

**Before submission:** fill in the instructor name; verify any required submission-copy count and rates; ensure the project status and dates match the team’s records; rehearse to the instructor’s time limit; and do not describe unverified data/model results as operational performance.
