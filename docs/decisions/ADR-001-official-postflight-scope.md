# ADR-001 — Official AeroGuard Delivery Scope: Drone Video → Local PC → YOLO

- **Date confirmed by Team Leader:** 2026-11-21
- **Decision status:** Leader-confirmed project scope; implementation and tests still subject to verification
- **Project:** AeroGuard – Phase 2
- **Scope owner:** Raveenthiran Abimanju (Project Lead)
- **Implementation owners:** Mohommad Fahim (hardware), Kanthasamy Kirushnavenu (camera), Silvester Kayaliniyan and Tharmanathan Sarvathan (AI/ML), Pratheepan Thikazhavan (software)

## Decision

The **official active delivery objective** is to use a custom drone and camera to **record environmental video**, transfer the recorded video **after the flight to a local PC**, run AI/YOLO inference on that PC, and produce **human-reviewable detections of potential mosquito breeding-risk environments**.

**Baseline workflow:** Drone camera records video → SD card/video transfer to local PC → preserve original video → extract/select frames with timestamps → run local YOLO detection → display bounding boxes, class and confidence on processed frames/video → manually inspect detections and record results.

A detected object is a **potential risk indicator**, **not confirmed mosquito breeding**. Human review is required to classify evidence.

## Explicit scope boundaries

### Required for the first verified end-to-end milestone
1. Safe and verified camera/video capture from the drone.
2. One genuine, retained drone-recorded input video transferred to the PC.
3. Reproducible local inference using an identified model checkpoint and class mapping.
4. Detection output with bounding boxes, labels, confidence and source-video provenance.
5. Manual review showing true/false examples and known model limitations.

### Existing software work: preserve and integrate in a later milestone
- Angular dashboard, ASP.NET Core API, SQL Server, private FastAPI inference service, access control, reports and PHI review remain part of the broader approved AeroGuard software work where applicable.
- **They are not blockers for proving local video-to-YOLO detection first.**
- GPS association is optional for the first video detection milestone; when unavailable or unsynchronized, do not invent map coordinates.

### Not part of this active baseline
- Onboard Raspberry Pi/Hailo inference.
- Live in-flight AI inference or 4G streaming/cloud inference.
- Grant-application upgrade proposals as if they were approved implementation requirements.
- Paddy/smart-farming detection as part of the current mosquito-detection delivery milestone.
- Claims of a completed operational field deployment.

Any future scope expansion requires explicit Team Leader approval and a new decision record. Existing verified code and approved contracts are not to be deleted merely because the near-term delivery sequence is narrowed.

## Safety and data rules
- No flight test until physical hardware, control, battery, failsafe and authorization requirements are checked.
- Preserve original video and original training data; use versioned working copies for experiments.
- Do not commit private field imagery, GPS-sensitive data, credentials or large model weights to Git.
- Results must distinguish **Verified**, **Reported / evidence pending**, **In progress**, **Planned** and **Blocked**.

## Source of authority
This record captures the Team Leader's explicit direction in the AeroGuard project conversation on 2026-11-21. It does **not** assert that any integration or flight has been completed.