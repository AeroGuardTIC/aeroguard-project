# Exp10 central deployment handoff — isolated candidate

Status: AI configuration specified; central launcher implementation, destination PC verification and release acceptance pending. This is a proposal for Thikal and Abi, not an executable configuration or approval to start services.

## 1. Component version selection

| Component | Inspected main commit | Acceptance |
| --- | --- | --- |
| AI service | ea870ce250eb5cc41cbd8237e3f2173b3486cd0a | Verified Exp10 image API source |
| Backend | b5ff629808e4baaddd8100cb203f3fac6747045e | Current inspected tip; integrated compatibility not established |
| Frontend | d0e5f53dfc1089e88f08672df6219c0468024cc8 | Current inspected tip; integrated compatibility not established |

Do not treat these three tips as an accepted release. Thikal must select compatible commits, migrations and builds; record them in a reviewed release manifest. Earlier staging verification used different Backend and Frontend commits. AI PR #5 (experimental DH12) and PR #6 (portable setup) remain separate review dependencies.

## 2. AI process configuration

Use the verified Exp10 CPU image inference candidate. Source from the pinned AI repository: scripts/app_contract_v1.py (SHA-256 26144c4a7bcfc5a2bda00e35837fabfb1d7587e7f2ee56625a8037c4dbd9bc64).

| Variable | Value |
| --- | --- |
| AEROGUARD_MODEL_PATH | Authorized local absolute checkpoint path |
| AEROGUARD_EXPECTED_SHA256 | 099f0888865a713681763e62e75f413419fe9544bf77231355d2c5a88e0a3817 |
| AEROGUARD_MODEL_NAME | aeroguard-exp10 |
| AEROGUARD_MODEL_VERSION | exp10-uniform_060_candidate-8f030337 |
| AEROGUARD_PROFILE | uniform_060_candidate |
| AEROGUARD_PROFILE_PATH | Absolute path to configs/exp10_uniform060.json |
| AEROGUARD_API_KEY | Private per-environment key, provisioned separately |
| YOLO_AUTOINSTALL | false |

Profile SHA-256: 8f030337a93c183a2bfa9ef0cfb8c050534fad4ec8d863c24c36a23b114cae9a.
Class-map SHA-256: b7443b823eed259ac2d9cdebe327fb63bd1601a599b092d99669c079c482887b.
Classes: 0 Artificial Container, 1 Breeding Place, 2 Drain-Inlet, 3 Tire.
Final confidence 0.60; input 512; initial confidence 0.001; NMS 0.50; max detections 100.

From the AI repository root, use the private venv Python and run uvicorn scripts.app_contract_v1:app --host 127.0.0.1 --port APPROVED_FREE_PORT --workers 1. The port token is a placeholder, not a runnable command. Verify source, checkpoint, profile hashes and private credential custody before launching. Never transfer credentials in Git.

Backend process settings:
- AiInference__Mode = FastApi
- AiInference__FastApi__BaseUrl = http://127.0.0.1:APPROVED_FREE_PORT
- AiInference__FastApi__ApiKey = matching private key
- AiInference__FastApi__ExpectedCheckpointSha256 = exact checkpoint SHA-256 above.

Validate actual configuration binding and Authorization Bearer /v1/infer settings against the selected Backend build. The inspected adapter sends multipart image and AnalysisAttemptId as UUID requestId, checks image dimensions when returned and enforces the configured checkpoint identity. Do not loosen its validation.

GET /health: HTTP 200 and modelReady=true. GET /v1/model: authenticate and verify name, version, checkpoint, class map and profile hash. POST /v1/infer: authorized test image, UUID, HTTP 200 and valid stored-pixel boxes. Never treat detections as confirmed sites.

## 3. STEP 35 — existing launcher adaptation required

Backend tools/stack/aeroguard-stack.ps1 already provides Check, Start, Status and Stop. Its REAL example is Exp05-oriented with expectedMigrations=11. The current launcher expects app_contract_v1.py directly in serviceDir, invokes app_contract_v1:app, and does not provision the Exp10 profile variables. Its documented E2E Start guard must remain intact.

Proposed changes for Thikal's review:
- Add an explicitly approved isolated destination-PC configuration, not a relabeled REAL/E2E environment. Preserve all protected-resource guards and fail closed for unsupported actions.
- Bind the verified Exp10 source/module path, profile path/hash, identity and profile settings to the same launch and process ownership checks. Verify /v1/model profile identity before accepting readiness.
- Use explicit approved component commits, build prerequisites and migration count; no automatic database creation, migration, restore, seed or reset without scope approval.
- Require unique ports, dedicated catalog/media/log locations, credentials and process ownership. Strengthen Stop ownership to track processes actually launched by this instance, not merely matching command lines. Do not stop another stack.
- Keep existing optional Photon/FFmpeg/PMTiles requirements and document which approved features require them. Preserve their integrity and isolation checks.
- Align Angular http-dev proxy with the isolated backend. The inspected frontend proxy.conf.json targets localhost:5181 and environment.http-dev.ts uses /api/v1. Do not point it at protected services. Validate production routing separately.
- Provide setup/configure/start/status/stop or equivalent commands through the existing launcher workflow; validate prerequisites, dry-run, controlled startup/stop and failure handling. Do not duplicate or bypass the existing safeguards.

No changes to Backend/Frontend code or launch scripts are included in this proposal.

## 4. STEP 36 — destination-PC acceptance gate

After approved isolated resources, compatible commits and authorized model transfer:
1. Verify destination prerequisites, private artifact integrity and clean builds.
2. Verify database identity, approved migrations and media storage isolation.
3. Start AI, Backend and Frontend in dependency order (Photon first where required); verify actual port ownership and health.
4. Verify authorized login, upload, image/video inference, persisted detections, dashboard and reports against approved test data. Verify human review, corrected class, missed risks, disputes and D34 review priority in approved scope.
5. Verify D8/DH12 import and dashboard only after their scope and packages are accepted; genuine footage rights and non-empty tracking are pending.
6. Verify restart persistence, controlled shutdown and protected resource preservation; record failures and evidence. Do not substitute earlier local results for destination-PC evidence.

## 5. STEP 37 — release gate

Independent review, approved candidate/model selection, security acceptance (including unresolved current SuperAdmin authentication and replay checks), actual destination-PC acceptance and Team Leader release authorization are required. No production deployment, REAL/E2E modification or merge authorization is granted here.

## Evidence and handoff

Local reported verification: STEP 33 6/6 kit files; STEP 33B 23/23 HTTP checks, 18 detections on one test image; STEP 33C4 9/9 clean environment checks, all 18 pinned application packages and actual model loading. Physical PC acceptance remains unverified. The original runtime and model were preserved.

AI portable setup PR: https://github.com/AeroGuardTIC/aeroguard-ai-service/pull/6
DH12 candidate PR: https://github.com/AeroGuardTIC/aeroguard-ai-service/pull/5
Local evidence hashes are documented in PR #6. Model weights, private logs, keys, datasets and backups remain in controlled storage.

Owners: Kayal — AI configuration and authorized checkpoint provisioning; Thikal — compatible builds, launcher adaptation and software acceptance; Abi — scope, approval and final release decision. Responsibilities are proposed coordination points, not proof of individual acceptance.
