# AeroGuard — Weekly Progress and Evidence Tracker v1.0

**Week of:** 2026-11-23 (proposed first review week)  
**Project scope:** Drone records video → video copied to local PC → local YOLO detects potential breeding-risk environments  
**Team Leader:** Raveenthiran Abimanju  
**Record status:** TEMPLATE / initial pending confirmations  
**Roadmap:** [Official Master Roadmap](AeroGuard_Official_Master_Roadmap_v1.0.md)

## Status definitions
- **Verified Done:** Evidence inspected and acceptance criteria pass.
- **Reported / evidence pending:** Person or previous report claims activity/results, but evidence is not independently checked in this review.
- **In Progress:** Assigned member confirms work underway; deliverable not accepted.
- **Planned:** Not started or not confirmed.
- **Blocked:** External input or dependency prevents progress.

## A. End-to-end gate tracking

| Gate | Owner | Current status | Last verified evidence | Missing evidence / blocker | Next action |
| --- | --- | --- | --- | --- | --- |
| G0 Scope / readiness | Raveenthiran Abimanju | Planned review | Leader clarified official scope in project discussion | Roadmap PR review and actual owner handover | Review/approve roadmap |
| G1 Real drone video | Mohommad Fahim / Kanthasamy Kirushnavenu | Blocked | Bench GPS success **reported**, not flight proof | Safe camera/video capture and real source video | Verify recording and safety checklist |
| G2 Local YOLO | Silvester Kayaliniyan / Tharmanathan Sarvathan | Reported / evidence pending | Experimental detections reported | Model/code/weights version, command and reproducible PC run | Handover tested inference pack |
| G3 Detection QA | Silvester Kayaliniyan / Tharmanathan Sarvathan | Reported / evidence pending | Sample manual review reported | Wider object-level QA and false-positive fixes | Set review set and QA summary |
| G4 End-to-end video detection | Raveenthiran Abimanju | Blocked | None accepted for real drone footage | G1–G3 | Run repeatable local end-to-end demo |
| G5 Software integration | Pratheepan Thikazhavan | Planned | Backend merge history visible in GitHub | Real AI contract, frontend/test readiness | Inventory interfaces only; no scope expansion |
| G6 GPS/reporting | Raveenthiran Abimanju and assigned leads | Planned | GPS bench fix reported | Synced telemetry and accepted local detection | Plan after baseline |

## B. Individual member update (each member fills their row)

| Full name | Scope responsibility | Verified since last review | In progress | Next action | Blocker / dependency | Evidence URL/path |
| --- | --- | --- | --- | --- | --- | --- |
| Raveenthiran Abimanju | Coordination and QA | Pending | Pending | Approve roadmap and priorities | Team handover | Pending |
| Mohommad Fahim | FC/GPS/flight safety | Pending | Pending | Hardware/safety status record | Camera readiness | Pending |
| Kanthasamy Kirushnavenu | Camera/video | Pending | Pending | Recording setup and sample media | Safe test clearance | Pending |
| Silvester Kayaliniyan | YOLO inference / QA | Pending | Pending | Reproducible model runner | Approved checkpoint | Pending |
| Tharmanathan Sarvathan | Dataset/checkpoint | Pending | Pending | Dataset and versioned checkpoint register | Annotation/source validation | Pending |
| Pratheepan Thikazhavan | Frontend/backend | Pending | Pending | Integration inventory and contracts | Approved AI interface | Pending |
| Kalaiyarasi Surenthiran | Hardware docs | Pending | Pending | Inventory/wiring evidence log | Source hardware records | Pending |
| Vinsika Sivarasa | Software docs | Pending | Pending | API/testing evidence index | Current code references | Pending |
| Arthika Shivamaniam | Documentation control | Pending | Pending | Evidence index/version register | All module handovers | Pending |

## C. Weekly summary to be filled after review

**Verified completed this week:** Pending evidence  
**Ongoing:** To be updated by owners  
**Planned next:** G0–G2 handovers and baseline confirmation  
**Top blockers:** Unverified real drone source video; reproducible AI model handover; missing consolidated project evidence  
**Decisions requiring Team Leader approval:** Any change to approved scope, unsafe hardware test, data handling change, destructive database action, production deployment or merge into main  
**Weekly reviewer and review date:** Pending

## D. Evidence rules

For each new claim, record:
1. Who performed the work and when.
2. Exact repository branch/commit **or** approved local evidence path (without exposing private media).
3. Test command/setup; observed outcome; limitations and failures.
4. Reviewer, review date and outcome.
5. Whether status is **Verified Done**, **Reported**, **In Progress**, **Planned** or **Blocked**.

Private field imagery, personal GPS records, model weights and secrets must not be uploaded to GitHub without approved handling rules.