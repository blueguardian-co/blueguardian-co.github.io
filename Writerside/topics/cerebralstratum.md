# CEREBRAL STRATUM

CEREBRAL STRATUM is BlueGuardian Co's GPS tracking and asset protection platform. It provides real-time location tracking, anomaly detection, and fleet management for consumers and B2B organisations, built on a multi-tenant architecture with strict data isolation between tenants.

## Documentation

Platform architecture, ADRs, session planning, and links to component documentation are published at:

→ [blueguardian.co/cerebralstratum](https://blueguardian.co/cerebralstratum)

Component-specific documentation:

| Component | URL |
|---|---|
| Platform (ADRs & Architecture) | [blueguardian.co/cerebralstratum](https://blueguardian.co/cerebralstratum) |
| Backend | [blueguardian.co/cerebralstratum-backend/](https://blueguardian.co/cerebralstratum-backend/) |
| Frontend | [blueguardian.co/cerebralstratum-frontend/](https://blueguardian.co/cerebralstratum-frontend/) |
| Firmware | [blueguardian.co/cerebralstratum-firmware/](https://blueguardian.co/cerebralstratum-firmware/) |

## Roadmap

The CEREBRAL STRATUM roadmap is tracked in YouTrack. A public-facing roadmap area is being established.

→ [youtrack.blueguardian.co](https://youtrack.blueguardian.co)

## Repositories

| Repository | Purpose |
|---|---|
| `cerebralstratum` | Platform-wide ADRs and architecture decisions |
| `cerebralstratum-backend` | Quarkus microservices, PostgreSQL/PostGIS, Kafka |
| `cerebralstratum-frontend` | Kotlin Multiplatform — web, Android, iOS, Desktop |
| `cerebralstratum-firmware` | ESP32-S3 firmware (Rust / esp-rs) |
| `gitops` | Kustomize manifests, environment promotion |
| `infra` | Ansible, OpenShift operator configuration |
