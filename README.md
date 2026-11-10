# AeroGuard

AeroGuard is an AI-assisted mosquito breeding-risk detection system. It uses post-flight drone imagery and YOLO11 inference to identify potential breeding-risk environments. Authorized Public Health Inspectors (PHIs) review the detections before evidence-based reporting.

## Repository purpose

This repository holds project management records, technical documentation, API contracts, approved architecture decisions, and integration plans. It does not contain application source code.

## Technology and source repositories

| Component | Technology | Repository |
| --- | --- | --- |
| Frontend | Angular | [aeroguard-frontend](https://github.com/AeroGuardTIC/aeroguard-frontend) |
| Backend | ASP.NET Core Web API and SQL Server | [aeroguard-backend](https://github.com/AeroGuardTIC/aeroguard-backend) |
| AI service | Python FastAPI and YOLO11 | [aeroguard-ai-service](https://github.com/AeroGuardTIC/aeroguard-ai-service) |

## Documentation

| Folder | Purpose |
| --- | --- |
| [docs/architecture/](docs/architecture/) | System boundaries, component diagrams, and architecture documentation |
| [docs/decisions/](docs/decisions/) | Decision records, approvals, and change requests |
| [docs/api-contracts/](docs/api-contracts/) | API specifications and examples using synthetic data |
| [docs/planning/](docs/planning/) | Roadmaps, milestones, and work plans |
| [docs/integration/](docs/integration/) | Integration flows and compatibility notes |
| [docs/testing/](docs/testing/) | Test plans and approved, sanitized verification evidence |

Follow the [contribution guide](CONTRIBUTING.md) when proposing changes.
