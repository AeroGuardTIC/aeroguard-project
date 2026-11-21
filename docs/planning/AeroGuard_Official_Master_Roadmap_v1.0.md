# AeroGuard Official Master Roadmap v1.0

**Date:** 2026-11-21  
**Status:** Proposed management baseline — pending PR review and merge approval  
**Team Leader:** Raveenthiran Abimanju  
**Scope decision:** [ADR-001 — Drone video to local PC to YOLO](../decisions/ADR-001-official-postflight-scope.md)

## 1. Success definition

> A real drone-recorded video is safely captured, copied to a local PC, processed by an identified YOLO model, and produces saved detection output with bounding boxes, class labels, confidence and manually reviewed evidence.

**Important:** Detection of potential mosquito breeding-risk environments is not confirmation of mosquito breeding. This is **post-flight processing on the local PC**, not onboard or cloud AI.

## 2. Priority and integration order

| Gate | Milestone | Evidence required to accept | Accountable lead | Starting status |
| --- | --- | --- | --- | --- |
| G0 | Freeze scope, inventory and evidence | Accepted scope record, owner matrix, inventory of actual records and gaps | Raveenthiran Abimanju | Planned |
| G1 | Safe drone video recording | Camera/SD settings, verified original drone video, physical and flight-safety clearance | Mohommad Fahim with Kanthasamy Kirushnavenu | **Blocked: actual drone-recorded video and safety clearance not yet supplied** |
| G2 | Reproducible local YOLO detection | Checkpoint identity, class map, PC environment, repeatable script/command, annotated outputs and original-video reference | Silvester Kayaliniyan with Tharmanathan Sarvathan | **In progress / evidence consolidation pending** |
| G3 | Manual detection QA | Object-level review, likely true/false detections, error list, false-positive improvement backlog | Silvester Kayaliniyan and Tharmanathan Sarvathan | **In progress / evidence consolidation pending** |
| G4 | First verified local end-to-end demo | Real drone source video → local PC inference → saved output → manual QA, reproduced by an independent reviewer | Raveenthiran Abimanju | **Blocked by G1–G3** |
| G5 | Optional software presentation / integration | Approved API contracts, backend and dashboard integration, secure evidence review, tests | Pratheepan Thikazhavan | **Planned after local G4 baseline** |
| G6 | GPS/evidence correlation and reporting | Valid synchronized GPS only; human-review report, provenance, access checks | Raveenthiran Abimanju with assigned leads | **Planned, not prerequisite for G4** |

A gate is **not Verified Done** until its stated evidence is checked. Reports of success or previously passing tests alone do not automatically complete another gate.

## 3. Workstreams — named accountability

| Team member | Ownership / next action |
| --- | --- |
| **Raveenthiran Abimanju** | Approve scope and gates, maintain priorities, accept test evidence, coordinate integration and approve merges. |
| **Mohommad Fahim** | Record actual RadioLink F722/INAV/GPS configuration, hardware/flight-safety status and readiness for camera/video tests. |
| **Kanthasamy Kirushnavenu** | Confirm actual camera mounting/SD recording settings and supply original verified sample drone video when safely recorded. |
| **Silvester Kayaliniyan** | Inventory YOLO inference scripts, model/class mapping, test outputs and manual false-positive review; define reproducible local inference. |
| **Tharmanathan Sarvathan** | Inventory source dataset, approved model checkpoint/hash, training/validation splits, annotation QA and reproducible model handover. |
| **Pratheepan Thikazhavan** | Audit Angular/ASP.NET Core/SQL Server branches, report software readiness, and propose the later local AI-to-dashboard integration contract. |
| **Kalaiyarasi Surenthiran** | Record hardware inventory, wiring, connection photos and test evidence, clearly separating completed and pending items. |
| **Vinsika Sivarasa** | Maintain documented software/API status, test evidence, architecture and module handover records. |
| **Arthika Shivamaniam** | Maintain master evidence index, document versions, meeting action log and monthly/weekly report consistency. |

**Coordination note:** These are scope-aligned responsibilities proposed from the existing role assignments. Named members' actual task acceptance, deadlines and deliverables require confirmation by the Team Leader and those members. Do not equate this roadmap with a report of work completed.

## 4. Known status, with evidence level

| Subsystem | What has been reported or directly observed | Evidence/verification gap |
| --- | --- | --- |
| Hardware | RadioLink F722 + INAV work and successful bench GPS 3D fix have been reported in team records. | Fresh wiring/safety audit, camera mount, genuine recorded flight video and video/GPS alignment not provided for this roadmap. |
| YOLO inference | Experimental inference and a small video sample review have been reported. | Reproducible model+code handover and independent run on the final PC not verified. |
| AI quality | A reviewed experimental sample included 12 detections; 4 likely correct **of one repeated object** and 8 likely false positives. | Not overall model precision; held-out benchmark and object-level QA are required. |
| Backend | BE-0 through BE-4 merged in GitHub; BE-4 includes MOCK AI adapter. | Real FastAPI inference, end-to-end video-to-dashboard flow and current test environment require verification. |
| Frontend | Angular source exists on feature branches; repository `main` is not the validated integrated frontend build. | PR review, contract alignment, tests and approved merge/acceptance. |
| AI service repo | Main branch contains planning and interface documents. | Production-ready service code and approved checkpoint not verified in main. |
| Management records | Project repo had placeholder folders for planning, decisions and testing when roadmap work began. | Populate approved decisions, issues and weekly evidence records through reviewed PRs. |

## 5. Proposed first two iterations

### Iteration A — baseline control and handovers
- Adopt the scope decision and this roadmap following review.
- Open centrally tracked issues for hardware video readiness, AI reproducibility, dataset/checkpoint provenance, software inventory and evidence register.
- Request each owner to supply **actual current status**, a verifiable file/commit/test reference, blockers and dependencies.
- Establish safe recording plan, test checklist and model handover format.
- **Exit:** One accepted inventory of facts and missing evidence, one agreed demonstration input and no ambiguous '100% complete' claims.

### Iteration B — smallest verified working demonstration
- Record and verify an authentic drone video after safety requirements are met.
- Run local PC video-to-YOLO inference with identified versioned model.
- Preserve the original video, generated output and an execution log/checklist.
- Review false positives and one unique object across multiple frames appropriately.
- **Exit:** Reviewer can repeat the video → inference → annotated output steps and inspect the evidence.

Do not make up fixed dates before owners confirm readiness and permissions.

## 6. GitHub operating rules

- Central management and evidence issues: **`AeroGuardTIC/aeroguard-project`**.
- Source code remains in **aeroguard-frontend**, **aeroguard-backend**, and **aeroguard-ai-service**.
- One issue per meaningful deliverable; issue body must include **Owner (full name), acceptance criteria, evidence, dependency, status**.
- Use focused `feature/` or `docs/` branches, then PRs; **do not directly merge into main**. Team Leader approval is required under existing contributing rules.
- Use status categories: **Backlog / Ready / In Progress / Review / Blocked / Verified Done**.
- Link evidence instead of asserting completion from a message alone.
- Never include secrets, user records, private imagery or unapproved datasets in GitHub.
- Do not change previously approved system requirements or historical records without an approved change record.

## 7. Definition of Done for the first demo

- [ ] Camera recording and flight-safety/authorization records verified.
- [ ] Original drone-recorded video file verified and retained.
- [ ] Local PC environment, YOLO checkpoint, class mapping and inference command recorded.
- [ ] Detection output saved with video reference and bounding boxes/classes/confidence.
- [ ] Human reviewer inspected representative correct and false detections.
- [ ] Findings and known limitations documented; no inaccurate claims of actual breeding confirmation.
- [ ] Second reviewer can reproduce or verify the complete workflow.

**Not yet accepted as completed:** G1–G4, pending evidence.

## 8. Weekly review

- **Monday:** Owners state 1–2 priorities and blockers.
- **Midweek:** Confirm handoff dependencies and update issue statuses.
- **Weekly review:** Team Leader checks evidence, approved PRs, current gate and next blockers.
- **Report:** Use [Weekly Tracker](AeroGuard_Weekly_Tracker_v1.0.md).

### Acceptance / merge status

This document is introduced through a review PR. Do not treat a draft branch as an approved or merged project policy until reviewed.