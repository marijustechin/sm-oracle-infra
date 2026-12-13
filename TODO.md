# sm-oracle-infra TODO

## How to use this roadmap

Items are unfinished planned work, not approved architectural decisions or authorization to execute. Use an explicitly scoped task under [AGENTS.md](AGENTS.md); repository work does not authorize live changes. Resolve decisions and prerequisites before dependent execution. Read-only tasks do not update this roadmap unless requested.

Necessary manual server changes must be documented, with reproducible scripts/configuration added where practical. Implemented and verified items are removed in the reviewable diff and recorded in [CHANGELOG.md](CHANGELOG.md); this does not imply human acceptance.

## 7. Deployment

The [application deployment contract](docs/application-deployment-contract.md) is reconciled against the application's confirmed runtime facts (ports 3000/3001, `/health/ready`, UID 10001, stateless + graceful SIGTERM, `prisma migrate deploy`, PostgreSQL 18). The infra-side foundation is in [deploy/](deploy/) and [docs/deployment.md](docs/deployment.md).

The application is **deployed and verified**. The current applied release is the configuration release `ci-ee19b7375e4d-r2` (2026-12-13; application images unchanged from `ci-ee19b7375e4d`, 2026-10-10) behind the Nginx/TLS edge. Earlier releases D-002, `d004-v2`, `d006-v1` and `d007-v1` are recorded in [docs/server.md](docs/server.md) and [CHANGELOG.md](CHANGELOG.md). A separate SapiensMetric review stack (MySQL) shares the host.

Open items:

- [ ] Verify a clean deploy from scratch and test rollback, with the explicit limitation that schema migrations are not reversed.
- [ ] Confirm the final application deployment workflow end-to-end (CI build → manifest → `stage`/`release` → post-deploy public assertions) as the last deployment-workflow acceptance item.
- [ ] Decide whether the invited-access `auth_basic` gate should stay disabled; the staging/demo site is publicly reachable and uploads/payments remain disabled.
- [ ] Confirm secret recovery custody/rotation procedure for the application secrets (the backup archives contain the current values; rotation has not been rehearsed).

## 8. Backups

Implementation is in [`backup/`](backup/) with the design and runbooks in
[docs/backups.md](docs/backups.md) and
[docs/sapiensmetric-backups.md](docs/sapiensmetric-backups.md). Scheduled
encrypted backups are complete for Sokoladas (PostgreSQL + media), SapiensMetric
(MySQL) and the ginAdmin workspace. Retained sets were restored in isolation on
2026-12-13; the owner confirmed independent encrypted copies and offline
decryption (LOCAL-002).

Open items:

- [ ] Decide whether the isolated restore test becomes a scheduled job or stays a
  manual, authorized maintenance run.
- [ ] Rehearse credential rotation for the backup rclone token and application
  secrets; no rotation has been performed.

## 9. Monitoring and maintenance

The next priority is minimal external availability monitoring (GIN-008): a public
check for `https://sokoladas.eu/`, `/api/auth/capabilities` and
`https://api.sapiensmetric.eu/health/ready`, plus disk-usage alerting. The
2026-12-13 API fault was found by inspection, not by an alert, and the reboot
downtime could only be inferred from proxy logs.

- [ ] Add minimal external availability and disk alerting (GIN-008).
- [ ] Container health monitoring beyond Docker restart policy.
- [ ] Log strategy and retention review.
- [ ] Security-update strategy and reboot cadence after unattended upgrades.
- [ ] Document routine maintenance.
- [ ] Confirm reserved OCI public IPv4 pricing/billing treatment; no spending
  limit or cost-check cadence is yet in place.

## 10. Disaster recovery

- [ ] Decide the rebuild boundary for OCI resource creation (instance, VCN,
  reserved IP, security list remain manual).
- [ ] Test rebuilding the VM from documentation/scripts end-to-end on a new
  instance (not yet performed; the data restores and a normal reboot are
  verified, but a replacement host is not).
- [ ] Ensure the public repository contains no secrets — keep the existing
  guardrails and secret scan; run the review on every change.

Completed and verified: full host-loss runbook
([docs/disaster-recovery.md](docs/disaster-recovery.md)), isolated PostgreSQL and
MySQL restores, workspace backup, and owner-confirmed offline recovery material.
