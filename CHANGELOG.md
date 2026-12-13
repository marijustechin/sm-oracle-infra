# Infrastructure Change Log

## 2026-12-13

### Documentation reconciled with verified infrastructure state (GIN-007) — Ready for review

Documentation-only reconciliation against the verified 2026-12-13 state. No
production configuration, deployment, service, backup policy, privilege, SSH,
firewall or application source was changed.

- **Current applied release:** `ci-ee19b7375e4d-r2` (2026-12-13) replaces
  `d007-v1` as the *current* release in `README.md`, `TODO.md`,
  `docs/application-deployment-contract.md` and `docs/deployment.md`.
  `d007-v1` is explicitly retained as the last committed approved manifest and
  as history, not silently rewritten. The current release is configuration-only:
  application images are unchanged from `ci-ee19b7375e4d` (source `ee19b737`,
  2026-10-10; web `sha256:46a4ab2b…`, api `sha256:ceb24790…`).
- **Host and software:** the live host runs Ubuntu 26.04.1 LTS ARM64, kernel
  `7.0.0-1017-oracle`, Docker 29.10.2 and Compose 5.8.1. The September 2026
  installation values remain dated history; the current observation is recorded
  in a new reconciliation section in `docs/server.md`.
- **Both applications:** the public documentation now names the SapiensMetric
  MySQL review stack as a second Compose project on the same host, not only
  Sokoladas. The `api` DNS collision and its correction are recorded as the
  `sokoladas-api` alias plus a unique-upstream naming rule in
  `docs/deployment.md`.
- **Backups and recovery:** `docs/backups.md`, `docs/sapiensmetric-backups.md`
  and `docs/disaster-recovery.md` now record the verified 2026-12-13 isolated
  PostgreSQL/MySQL restores, the daily ginAdmin workspace backup, the
  owner-confirmed independent encrypted copies and offline decryption
  (LOCAL-002), and the remaining manual-restore limitation. The earlier
  "owner must still confirm" statements are explicitly superseded.
- **Reboot:** a normal host reboot on 2026-12-13 recovered both stacks,
  Docker/containerd, all volumes, migrations, TLS and the three backup timers
  automatically. This is distinguished from a new-host rebuild, which remains
  untested.
- **Operating model:** `AGENTS.md` and `README.md` now record the accepted roles
  (Marijus, Današas, Sakras-dev, Sakras-admin Oracle and CachyOS), the transition
  from the wrapper-only model to broad administration capability governed by
  task authorization, and the principle that technical capability is not
  authorized responsibility. OpenCode permissions are explicitly not an OS
  security boundary. Detailed privilege mechanics stay in the private
  administration workspace.
- **Public hygiene:** no credentials, tokens, private keys or recovery secret
  values were found. The Google Drive account address is personal data; it was
  removed from current operational documents and replaced with a reference to
  the private administration workspace. Historical entries are redacted in place
  where they contained the address; Git history and repository visibility are
  unchanged.
- **Verification:** `bash scripts/tests/run-all.sh` is the repository gate. Node
  is not installed on the production host, so the Node-based workflow checks run
  in GitHub CI; the bash/Python suites and link/workflow checks are run locally
  where tooling permits. GitHub Actions CI is checked after push.

State reconciliation: updated `README.md`, `AGENTS.md`, `TODO.md`,
`docs/application-deployment-contract.md`, `docs/deployment.md`,
`docs/backups.md`, `docs/sapiensmetric-backups.md`,
`docs/disaster-recovery.md`, `docs/domain-https-plan.md`, `docs/server.md` and
this CHANGELOG; `docs/application-architecture.md` and the historical runbooks
are unaffected because their accepted architecture and dated procedures did not
change.


## 2026-12-13

### Backup storage and disaster recovery verified; workspace backup added (GIN-009) — Ready for review

Backup discovery, a full isolated restore verification of both applications and
the host-loss recovery documentation were completed. The existing encrypted
rclone `crypt` infrastructure was reused; no new backup system was introduced.

- **Destination:** the live remote already belongs to the owner-approved Google
  account (address redacted for public hygiene; recorded in the private
  administration workspace); the Drive API confirms the token owner
  and the `atsargines-kopijos/sokoladas` folder owner. No transition was needed
  and no existing set was deleted.
- **Verified sets:** `sokoladas-backups/sets/2026-12-13T010345Z` (PostgreSQL:
  15 tables, 11 foreign keys, media references present, metadata-matching row
  counts) and `sapiensmetric-backups/sets/2026-12-13T013132Z` (MySQL: 7 tables,
  7 migrations, metadata-matching counts) were downloaded, checksum-verified and
  restored into throwaway `--network none` containers. Fresh sets were also
  created and verified end-to-end, then removed so the existing retention
  schedule is unchanged. Live databases were not written.
- **Workspace:** new `ginadmin-backups/sets/` prefix on the same encrypted
  remote, written by a daily `ginadmin-backup.timer` (14 daily + 8 weekly). The
  archive contains the ginAdmin workspace and its local Git history and excludes
  `.credentials/`, temporary files and OpenCode runtime data. Install and
  recovery details are in the private workspace (`docs/workspace-backup.md`).
- **Recovery documentation:** [docs/disaster-recovery.md](docs/disaster-recovery.md)
  is the complete host-loss runbook, including the independent materials the
  owner must retain (Google account, crypt password/salt, OCI and DNS access) and
  the deletion risk of the live full-scope rclone token.
- `docs/backups.md` and `docs/sapiensmetric-backups.md` now record the verified
  destination account, the 2026-12-13 restore evidence, the workspace backup and
  the independent-copy recommendation. The independent copy must be taken from
  the encrypted `gdrive:` tree, not `crypt:` (which decrypts); the procedure was
  corrected on 2026-12-13.
- **Owner handover pending:** a token-free recovery config is staged on the
  server for transfer to the owner's computer; formal closure waits until the
  owner confirms local `rclone lsd crypt:` access and possession of the crypt
  password/salt.
- No change to application images, live data, DNS, SSH, firewall or credentials.

Verification: the ginAdmin workspace command `sudo ./scripts/verify-backup-dr.sh`
passes the three timers, the Drive account identity, checksum verification of the
newest set of each job, the latest isolated restore evidence and the workspace
archive's `git fsck`; two expected warnings record owner-held materials that
cannot be verified from the server. The isolated restore scripts wrote evidence
under `/opt/sokoladas-staging/backup/restore-evidence/` and
`/opt/sapiensmetric-review/backup/restore-evidence/`.

Limitations: a complete rebuild on a brand-new VM was not performed; OCI
provisioning and certificate reissuance remain manual. The owner must confirm
that the offline crypt-password bundle exists outside the VM.

### Proxy upstream made collision-free on the shared host (GIN-003) — Ready for review

The Sokoladas proxy resolved `/api` and `/media/` through the Compose service
name `api`, which is **not unique** on `sokoladas-demo`: the SapiensMetric review
stack attaches its own `api` service to the shared `sokoladas-staging_edge`
network, and the Sokoladas proxy belongs to both `edge` and `app`. Docker's
embedded DNS answered `api` with the SapiensMetric container
(`172.18.0.3:3001`, closed), so Nginx returned `502` for every public `/api`
request while the Sokoladas API itself was healthy on `172.20.0.4:3001`. The
collision was confirmed by per-network-namespace TCP counters, not inferred; the
diagnosis is recorded in the workspace GIN-003 task record
(`~/ginAdmin/tasks/current/GIN-003-sokoladas-api-502.md`).

- `deploy/compose.yaml`: the `api` service now declares the explicit network
  alias `sokoladas-api` on the `app` network
  (`networks: {app: {aliases: [sokoladas-api]}, db, egress}`). The alias exists
  only on `app`, the network the proxy shares with the API, so no other project
  can shadow it.
- `deploy/proxy/nginx.conf`: `api_upstream` is now
  `server sokoladas-api:3001 resolve;`.
- `docs/application-deployment-contract.md` and `docs/deployment.md`: the
  contract records the routing name and [deployment.md](docs/deployment.md#proxy-upstream-names-on-shared-networks-gin-003-2026-12-13)
  records the shared-network naming rule.
- Scope: no other upstream name is ambiguous on this host. `frontend` (3000) is
  unique to this project and `sapiensmetric-api` is already an explicit alias;
  neither is changed. No application image, database, firewall, SSH or
  SapiensMetric configuration is touched.

Verification at this commit: `docker compose config` accepts and renders the
alias; `nginx -t` (pinned Nginx image, dummy certificates) accepts the upstream;
the repository bash/Python test suites pass under CI-equivalent conditions
(`umask 0022`, non-group-writable checkout; 7/7 suites). Local limitation: Node.js
is not installed on the host, so `scripts/tests/run-all.sh` exits 2 with
"missing required tools: node" and the two Node-based workflow checks run in
GitHub CI only. The aggregate gate is therefore **not** claimed locally.

Deployment status is recorded in the next section once the trusted template and a
new immutable release are installed and verified; repository content alone is not
installed state.

#### Deployed and verified (2026-12-13)

- Template refreshed from this commit: `VERSION 6303065da513…`; the previous
  template was archived at
  `/opt/sokoladas-staging/template.bak.20261213T132706Z`.
- New immutable release `ci-ee19b7375e4d-r2` staged from the trusted template
  and applied with `sudo sokoladas-deploy release ci-ee19b7375e4d-r2`
  (13:27:20Z–13:27:45Z). Same application images as `ci-ee19b7375e4d`; no
  application change.
- `prisma migrate deploy`: "No pending migrations to apply" (6 migrations, no
  new row in `_prisma_migrations`).
- Verified: `/` `200`, `/health/ready` `200`, `/api/auth/capabilities` `200`,
  unauthenticated `/api/auth/me` `401`; SapiensMetric `/health/ready` `200` and
  `/auth/me` `401`; proxy resolves `sokoladas-api` → `172.20.0.4`; no upstream
  connection failures in the proxy log.
- Rollback: re-apply `ci-ee19b7375e4d` to restore the previous proxy/Compose
  configuration (image rollback alone would not), or restore
  `template.bak.20261213T132706Z` and re-stage. See
  [server.md](docs/server.md#sokoladas-api-routing-correction--release-ci-ee19b7375e4d-r2-applied-and-verified--2026-12-13--ready-for-review).

State reconciliation: updated `deploy/compose.yaml`, `deploy/proxy/nginx.conf`,
`docs/application-deployment-contract.md`, `docs/deployment.md`, `docs/server.md`
and this CHANGELOG; `README.md` and `TODO.md` are unaffected by this change
(their recorded current release/image versions were already stale before it and
remain the separately scoped GIN-007 reconciliation); `docs/backups.md` and the
SapiensMetric documentation are unaffected because no backup, database or
SapiensMetric configuration changed.

## 2026-10-12

### SapiensMetric scoped API update + role check (T-023) — Ready for review

Added to the one-time maintenance bootstrap (still fixed wrappers only, no
`NOPASSWD:ALL`, no Docker group, verified environment):

- `backup/sapiensmetric-api-update.sh` + wrapper
  `sapiensmetric-maint-api-update`: pins the reviewed immutable API image digest
  from `/etc/sapiensmetric/api-image`, runs the explicit migration, recreates the
  `api` container, waits for HTTPS readiness, prints the running image digest, and
  performs a **credential-safe** role-contract check (temporary account via the
  operator workflow exercised through login + refresh + `/auth/me`, then removed).
- `backup/verify-api-role.mjs`: prints only HTTP statuses and role values — never
  passwords, tokens or cookies.

### SapiensMetric review routing added to the proxy template (T-023) — Ready for review

Repository-side preparation for a separate SapiensMetric review application hosted
on the same `sokoladas-demo` host (SapiensMetric task T-023). The authoritative
proxy template gains **additive-only** routing; no existing configuration is
replaced:

- `deploy/proxy/nginx.conf`: a `sapiensmetric_api` upstream
  (`sapiensmetric-api:3000`), an HTTP ACME-challenge + HTTPS-redirect server for
  `api.sapiensmetric.eu`, and an HTTPS server proxying to the SapiensMetric API
  (with `X-Robots-Tag: noindex`). The existing `sokoladas.eu`/`www` servers are
  unchanged; the shared `acme_webroot`/`letsencrypt` volumes issue and renew the
  new certificate through the existing certbot model.
- The api HTTPS server block is delimited by `# >>> sapiensmetric-review-https >>>`
  / `# <<< sapiensmetric-review-https <<<` markers so the SapiensMetric installer
  can render an HTTP-only variant for the first certificate issuance, then install
  the full config (`nginx -t` before every reload).
- Validated with `nginx -t` (dummy certificates): syntax and structure are valid.

No live change was made. The template must be **refreshed by an administrator
(root)** and the certificate issued before the routing takes effect; the
SapiensMetric application and its Compose project live in the separate
SapiensMetric repository (`deploy/compose.yaml` project `sapiensmetric-review`),
not here. Sokoladas protection, ordering and rollback are recorded in the
SapiensMetric task's `docs/closed-review-deployment.md` and `deploy/README.md`.

### SapiensMetric MySQL backup job added (T-023) — Ready for review

A **separate** encrypted off-server backup job for the SapiensMetric stack,
reusing the existing rclone `crypt` remote with its own path
(`sapiensmetric-backups/sets`), config, state, log, run lock and systemd timer:

- `backup/sapiensmetric-backup.sh` (`run`/`snapshot`/`status`/`check-remote`/`retention`)
  — MySQL logical dump + config archive + row-count metadata, upload-verify,
  and the same retention policy (7 daily + 4 weekly).
- `backup/systemd/sapiensmetric-backup.{service,timer}` (daily ~03:30
  Europe/Vilnius) and `backup/sapiensmetric-backup.env.example`.
- `backup/sapiensmetric-backup-install.sh` (installs the script, config and
  units; `--enable-timer`, `--run-now`) and `backup/sapiensmetric-restore-verify.sh`
  (downloads a set, restores it into an isolated `--network none` MySQL, compares
  counts to the metadata, cleans up — never touching the live databases).
- `docs/sapiensmetric-backups.md` — design, install and the **MySQL restore
  procedure**; `docs/backups.md` now states the scope boundary (the Sokoladas
  PostgreSQL dump does **not** cover SapiensMetric).

Not executed live; the first scheduled run and a restore test remain unobserved.

Ready for review, not Human accepted.

## 2026-10-08

### Automatic staging deployment (H-015) — verified — Ready for review

The application CI now deploys verified `main` releases to staging through the
existing restricted entry point (no new mechanism):

- `smshop` `.github/workflows/ci.yml`: a `changes` job (documentation-only
  detection) and a `deploy` job gated on `workflow`/`verify`/`build`/`release`;
  trusted events only (push to `main` or explicit `workflow_dispatch`), PRs
  excluded. It reuses the run's release manifest via stdin, rejects stale runs,
  pins the host key, serializes with `concurrency` + the server lock and verifies
  live health. A missing `DEPLOY_SSH_KEY` now fails the job; docs-only and
  stale-run skips are preserved.
- A dedicated least-privilege SSH key was installed on the `deploy` account
  (`no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty`); deploy sudo
  restrictions are unchanged.
- Contract/boundary updated (`docs/application-deployment-contract.md`,
  `docs/deployment.md`).

Verified live by `smshop` run `37840767185` (source `02a62de`): the `deploy` job
executed stage/release/status/health; applied release `ci-02a62de6e3b7`
(previous `d007-v1`; web `sha256:ddd3a6a5…`, api `sha256:5b0a3f70…`); evidence
`20261008T204746Z-ci-02a62de6e3b7` `finalStatus: success`.

Ready for review, not Human accepted.

### Infra test gate (H-014) — Ready for review

Added an authoritative aggregate test gate and wired it into CI:

- `scripts/tests/run-all.sh` runs the deployment, entry-point, staging, backup,
  release-manifest resolver and workflow-checker fixture suites, declares its
  runtime prerequisites (bash, python3, node, rclone, docker, git, flock, tar,
  sha256sum, mktemp) and fails if any is missing — suites are never silently
  skipped. Any suite failure exits nonzero.
- `.github/workflows/ci.yml`: new `Infra tests` job runs the same command
  (rclone installed); the existing `Workflow checks` job is unchanged.

Ready for review, not Human accepted.

### CI release gate (H-012) — Ready for review

Merged image publication into a single application workflow so images are
published to GHCR only after the required checks pass for the exact commit:

- `.github/workflows/ci.yml`: `build` (`needs: [workflow, verify]`, trusted
  events only, `packages: write` scoped to it, checks out `${{ github.sha }}`)
  and `release` (`needs: [build]`). Image repositories, SHA tags, revision
  labels, immutable digests, `linux/arm64` and the Turnstile build argument are
  unchanged.
- The independent `.github/workflows/images.yml` was removed so it cannot bypass
  the gate; the build-config test now asserts the gate.
- Checker baseline policy: an explicit non-zero baseline that is unavailable now
  fails; a zero baseline checks the tip only; local runs cover tip + working tree
  (`scripts/ci/check-workflow.mjs` in both repositories, 15 fixture tests).

Ready for review, not Human accepted.

### Mechanical workflow checks (H-011) — Ready for review

Added dependency-free workflow checks and CI, alongside the application
repository:

- `scripts/ci/check-workflow.mjs` (`commits`, `tasks`, `links`, `all`) and
  `scripts/ci/check-workflow.test.mjs` (13 fixture tests); identical copies live
  in `smshop`.
- `.github/workflows/ci.yml` runs the checks over the push/PR range and runs the
  fixture tests.
- Policy, accepted commit formats, exemptions and parser scope are documented in
  `AGENTS.md` section 10 and `smshop/docs/task-workflow.md`.
- Also fixed three pre-existing broken local links found by the checker:
  `TODO.md` (`d-007-v1` → `d007-v1` anchor) and two `docs/deployment.md`
  relative links (`../deploy/catalog-import/README.md`,
  `../deploy/entrypoint/README.md`).

Ready for review, not Human accepted.

### Encrypted Google Drive backups (BACKUP-001) — deployed and verified — Ready for review

Encrypted off-server backups to Google Drive and an isolated restore verifier
are implemented, installed, authorized and verified end to end.

- `backup/sokoladas-backup.sh`: consistent `pg_dump -Fc`, media archive,
  config/host-secret archive (incl. the applied release manifest), metadata and
  a completion marker; uploads via an rclone `crypt` remote (client-side
  encryption), re-downloads and checksum-verifies before marking success, then
  prunes by the retention policy. Coordinates with `stage`/`release`/`rollback`
  via the shared deploy lock; an exclusive run lock prevents overlap; failures
  keep the last good set and are notified via the existing Resend channel.
- `backup/sokoladas-restore-verify.sh`: downloads/decrypts a set and restores it
  into a throwaway PostgreSQL container on `--network none`, comparing row
  counts and referenced media against the set's own `metadata.json`.
- `backup/install-backup.sh`, `backup/systemd/*`, `backup/backup.env.example`,
  `backup/rclone.conf.example`: installer, daily ~03:00 `Europe/Vilnius` timer
  (`Persistent=true`), retention 7 daily + 4 weekly.
- Tests `scripts/tests/test_backup.sh` (19 checks, incl. a real local rclone
  crypt round-trip, retention safety and media/metadata checks) pass.
- Installed on `sokoladas-demo`: rclone, scripts under `/usr/local/sbin/`,
  config under `/etc/sokoladas-staging/backup/` (root, 0600), crypt
  password/salt generated, recovery bundle copied off-server. The `deploy`
  account's permissions are unchanged.

Live verification (2026-10-08):

- Google authorization completed for the owner-approved account (address
  redacted for public hygiene; recorded in the private administration workspace)
  (token
  installed via stdin from `rclone authorize`, never printed or logged). The
  destination folder identity was verified before pinning: exactly one
  `atsargines-kopijos/sokoladas` folder (`root_folder_id
  1cHz13zFh1bvkfzCrEPCYN1-TkrKAdcmG`); no duplicate was created. The remote uses
  `scope = drive` (full Drive; `drive.file` cannot see the pre-existing folder).
- First off-server backup set `2026-10-08T050351Z`: `db.dump` 38 KB,
  `media.tar.gz` 422 KB, `config.tar.gz` 5.3 KB; uploaded, then re-downloaded and
  checksum-verified, with a `COMPLETE` marker; nothing was pruned (no old sets).
- Downloaded restore test passed: the set was fetched from Drive, decrypted,
  restored into an isolated `--network none` PostgreSQL 18 container
  (`pg_restore --no-owner --no-privileges`), and the restored counts matched the
  backup metadata (4 users, 5 catalogue products, 9 tags, 5 ratings, 5 media
  references) with all referenced media present. Evidence retained under
  `/opt/sokoladas-staging/backup/restore-evidence/`; only the throwaway
  container and temporary extraction dirs were removed.
- Failure notification exercised through the existing Resend channel
  (`NOTIFY_TO` set to the owner-approved mailbox): delivered.
- `sokoladas-backup.timer` is enabled and active; next run
  `2026-10-09 03:00:59 EEST`.
- Recovery material (crypt password/salt) kept off-server at
  `~/sokoladas-backup-recovery/` on the operator's machine; the plaintext copy
  was removed from the server and the OAuth token is excluded from backup
  archives.

Ready for review, not Human accepted.

### d007-v1 — authentication UI polish deployed via the unattended pipeline — Ready for review

First application release published through the unattended `stage` → `release`
entry point, with no administrator staging step.

- Source `smshop` `bff755f` (A-013: the shared Turnstile widget is centered with
  balanced vertical spacing; the header `Prisijungti` action uses the
  chocolate/cream hover and `focus-visible` treatment). `Images` run
  `37687040040`.
- Immutable digests (both `linux/arm64`; the image revision label equals
  `bff755f…`): web
  `ghcr.io/marijustechin/smshop-web@sha256:80e61b97c290a470a9e03fef39458466cf98b22815dd2cd743859aa99f79f677`,
  api
  `ghcr.io/marijustechin/smshop-api@sha256:401f45c48aba949446099f93d2f653d1498f8fdae1019e280ee8267530a6a64f`.
- Manifest `deploy/releases/d007-v1.json`; staged by `deploy` from stdin
  (`stage d007-v1`), then `release d007-v1`. Applied state `d007-v1`
  (`previousReleaseId: d006-v1`); evidence
  `/opt/sokoladas-staging/evidence/20261007T211629Z-d007-v1/` `finalStatus:
  success`.
- Migrations: no pending. Catalogue (5 products) and media (5 files) unchanged;
  only `api` and `frontend` were recreated with the new digests (proxy/certbot
  restarted per the standard release sequence).
- Live checks: apex, branding, `/prisijungti`, `/registracija`,
  `/pamirsau-slaptazodi`, `/tortai` `200`; unauthenticated `/api/auth/me` `401`;
  `/media/products/…webp` `200 image/webp`. The served DOM contains the
  Turnstile wrapper `flex justify-center py-1` and the login anchor's
  `hover:bg-primary hover:text-on-primary focus-visible:bg-primary
  focus-visible:text-on-primary`; the served CSS contains the chocolate
  (`#522c1b`) / cream (`#faf7f4`) token utilities.
- Visual: headless Chromium (desktop and mobile) confirms the centered Turnstile
  widget and the unchanged default header/`Prisijungti` action. Hover and
  `focus-visible` pseudo-classes could not be captured by the available headless
  screenshot tooling; they are verified by the live DOM classes, the served CSS
  and the unit tests.

Ready for review, not Human accepted.

## 2026-10-07

### Unattended release staging through the `deploy` entry point — Ready for review

Extended the scoped entry point with `stage <release-id>` so ordinary releases no
longer need an administrator to build the release directory.

- `deploy/entrypoint/sokoladas-deploy`: new `stage` command. It accepts only a
  bounded (≤ 64 KiB) JSON manifest on stdin, writes it to a private root-owned
  temporary file, and validates it strictly (schema, matching `releaseId`,
  `source.repository`, immutable GHCR digests, `linux/arm64`, 40-hex commit, and
  rejection of unknown fields). A shared root-owned lock
  (`/opt/sokoladas-staging/state/deploy.lock`) serializes `stage`/`release`/
  `rollback` and is held across `exec`. The release tree must contain no symlinks
  or special files; the expected owner is root under sudo.
- `deploy/stage.sh`: builds the release directory from the versioned, root-owned
  template (`/opt/sokoladas-staging/template`) and non-secret host-env
  (`/etc/sokoladas-staging/hostenv`), atomically (private temp dir + single
  rename). Re-staging an id with identical content is idempotent; different
  content is refused; historical release directories are never rebuilt.
- `deploy/entrypoint/install-template.sh` (administrator): installs/refreshes the
  template and host-env. `deploy/entrypoint/install-release-script.sh`
  (administrator): replaces only `deploy.sh` in an existing release and refuses
  if any other file would change.
- `deploy/deploy.sh`: re-applying the already-applied release no longer moves
  `previousReleaseId`.
- Tests: `scripts/tests/test_deploy_release.sh` 41 checks (adds rollback-state
  preservation), `scripts/tests/test_entrypoint.sh` 29, `scripts/tests/test_stage.sh`
  24 — all passing.

Installed and verified live on `sokoladas-demo`:

- Entry point `/usr/local/sbin/sokoladas-deploy` (root:root 0755) sha256
  `8d42ff8d50f7307fa6b0f9b4a15388edea7b144044352a6039280702c53684f9` matches the
  repository source; the previous version is archived at
  `/root/sokoladas-followup-20261007/sokoladas-deploy.pre-stage.bak`. Sudoers is
  unchanged (`deploy ALL=(root) NOPASSWD: /usr/local/sbin/sokoladas-deploy`).
- Template installed at `/opt/sokoladas-staging/template` (VERSION
  `tree-be12317d0a41d9e390a3851b410f8c8d43e447682aff92bbea0e50fcd1fb0e26`);
  host-env at `/etc/sokoladas-staging/hostenv` seeded from `d006-v1` (hashes
  match). Both are root-owned and not group/other writable.
- `d006-v1/deploy.sh` repaired in place with the administrator tool (before
  `09226cdd…`, after `7cdfe1ad…`); the release manifest, `images.env`, rollback
  target and original evidence were untouched.
- `stage d006-pipeline-check` through `deploy` (current `d006-v1` image digests)
  built a root-owned release accepted by the entry point; re-staging identical
  content was an idempotent no-op; different content, an executable payload and
  an unknown field were all refused; no staging leftovers remained.
- `release d006-v1` re-applied the current release: `previousReleaseId` stayed
  `d005-v1`, no container was recreated (identical ids and `StartedAt`), no data
  changed (5 catalogue products, 5 media files), and the migration reported "No
  pending migrations to apply". Evidence
  `/opt/sokoladas-staging/evidence/20261007T204651Z-d006-v1/` `finalStatus:
  success`.
- Re-checked as `deploy`: arbitrary sudo, `sudo bash`, `sudo docker ps`,
  `sudo systemctl`, `sudo cat /etc/shadow`, direct `docker ps`,
  `sudo VAR=value …`, secret-file read and release-root write are all refused;
  only the entry point is permitted. Lock serialization was observed live (a
  `stage` waited ~8 s for a held lock).

Limitations: a full stage→release of a *new application version* was not
performed — the current digests were staged and the current release re-applied.
Rollback was tested in isolation (local checks plus safe precondition failures),
not by switching the live application; the staged verification release
`d006-pipeline-check` remains staged and was never applied.

Ready for review, not Human accepted.

### Scoped deployment access — `deploy` unrestricted sudo removed — Ready for review

Replaced `deploy ALL=(ALL) NOPASSWD:ALL` on `sokoladas-demo` with a single
root-owned entry point.

- `/usr/local/sbin/sokoladas-deploy` (root:root 0755) accepts only `status`,
  `release <id>` and `rollback <id|previous>`. Sudoers now grants
  `deploy ALL=(root) NOPASSWD: /usr/local/sbin/sokoladas-deploy` with
  `Defaults:deploy env_reset` and `!setenv` (file
  `/etc/sudoers.d/90-sokoladas-deploy`, root:root 0440, `visudo -c` OK). Source:
  [`deploy/entrypoint/`](deploy/entrypoint/README.md).
- The entry point discards the caller environment, validates the release id and
  resolved path, requires the whole release tree to be root-owned and not
  group/other writable, and validates the manifest (only the project's GHCR
  `smshop-web`/`smshop-api` repositories pinned by immutable `@sha256:`,
  `linux/arm64`, 40-hex commit).
- Verified as `deploy`: `sudo -l` lists only the entry point; `sudo whoami`,
  `sudo bash`, `sudo docker ps`, `sudo systemctl`, `sudo cat /etc/shadow`, direct
  `docker ps`, `sudo VAR=value …` and malformed release ids/manifests (wrong repo,
  mutable tag, releaseId mismatch, group/other-writable manifest or config) are
  all denied; `status` works; `release d006-v1` completed with no container
  recreation and no pending migrations. `ubuntu` SSH + passwordless sudo
  unchanged. Previous grant archived at
  `/root/90-sokoladas-deploy.pre-scoped.bak`.
- Limitation: re-running `release <id>` for the already-applied id rewrites
  `previousReleaseId` to that same id (deploy.sh behavior); staging a release
  directory remains a privileged manual step.

Ready for review, not Human accepted.

> **2026-10-07 correction.** The scoped-deploy verification recorded here claimed
> `release d006-v1` "completed with no container recreation", but no evidence
> directory from that `release` run was retained (only the 21:57/21:59 local
> `d006-v1` evidence exists); that observation can no longer be independently
> verified and is a historical report only. The `previousReleaseId` limitation is
> fixed in `deploy/deploy.sh`, and "staging a release directory remains a
> privileged manual step" is superseded by the unattended staging entry above
> (2026-10-07).

### D-006 release d006-v1 deployed (catalogue + persistent media) — Ready for review

Manifest-driven release `d006-v1` deployed to `sokoladas-demo`, publishing the
current application catalogue. Source `smshop` `9069715`; Images run
`37669495907` (attempt 1, green); infra wiring `c0600df`; manifest `a63eefe`.

- Images: web `ghcr.io/marijustechin/smshop-web@sha256:5e68f161…`, api
  `ghcr.io/marijustechin/smshop-api@sha256:8699cf87…` (both `linux/arm64`).
  Previous release `d005-v1`.
- Applied state: `releaseId: d006-v1`, `previousReleaseId: d005-v1`; evidence
  `evidence/20261007T185735Z-d006-v1/` `finalStatus: success`.
- Migrations applied: `20260923153611_add_user_roles`,
  `20260924180329_add_product_catalogue_and_shop`,
  `20260924200000_catalogue_tags_and_legacy_ratings` (previously only the auth
  migration was applied).
- Persistent product media: new `media_data` volume
  (`sokoladas-staging_media_data`) mounted at `/var/lib/sokoladas-media` with
  `MEDIA_STORAGE_DIR`; a one-shot `media-init` service creates and chowns
  `products/` to UID 10001 before the API starts; nginx routes `/media/` to the
  API upstream.
- Catalogue import (`deploy/catalog-import/`): 5 products + the `tortai`
  category + 9 tags + verified legacy ratings; the 5 referenced `.webp` images
  were placed in the media volume. `tortas-violeta` (2592 chars) is imported
  verbatim, over the 1000-char catalogue editorial limit; it must be shortened
  by the employee before its next admin save.
- Web image now ships `apps/web/public`, so branding assets and the favicon
  return `200` (previously missing from the runtime image).
- Pre-deploy database backup retrieved to the development machine
  (`backups/sokoladas_staging_20261007T184939Z.dump`; SHA-256 verified;
  `pg_restore --list` reads 46 TOC entries). No pre-existing uploaded media
  existed. The server database was never replaced with the development database.
- Live verification: homepage + branding `200`; `/tortai` and all five detail
  pages `200`; public API returns tags and ratings with no commercial fields;
  `/media/products/…` serves `200 image/webp` with immutable caching; authorized
  admin access (temporary HS256 access token) listed 5 products/9 tags and
  uploaded a temporary image that was publicly served, then the upload and the
  temporary admin were removed; media survived `--force-recreate api`; HTTP→HTTPS
  and www→apex `308`; `X-Robots-Tag: noindex` and the disabled invited-access
  gate unchanged; only the proxy publishes `80/443`.
- Limitations: OCI Always Free eligibility could **not** be verified (no OCI
  account/Console/CLI access available to the agent; instance shape is not
  evidence). A full interactive login was not exercised — Turnstile is enforced
  and there is no browser; the login endpoint returns `403 TURNSTILE_REQUIRED`
  without a challenge token. Pixel-level responsive screenshots were not
  captured (no browser); layout is verified by component tests plus the served
  Tailwind utilities (`max-w-7xl`, `lg:grid-cols-2`).
- Deferred: single 1×1 grayscale+alpha PNGs are rejected as `INVALID_IMAGE`
  (normal photo inputs are unaffected).

Ready for review, not Human accepted.

### Persistent product media and catalogue import (infra wiring) — Ready for review

Prepared the staging infrastructure for the catalogue release.

- [`deploy/compose.yaml`](deploy/compose.yaml): `media_data` named volume and
  `MEDIA_STORAGE_DIR=/var/lib/sokoladas-media` for `api`; a `media-init` one-shot
  service (root, profile `tools`) that creates and chowns
  `<MEDIA_STORAGE_DIR>/products` to UID 10001. No other service changes, no new
  published ports.
- [`deploy/deploy.sh`](deploy/deploy.sh): runs `media-init` after migrations and
  before the app services in `release` (and in the legacy `deploy`).
- [`deploy/proxy/nginx.conf`](deploy/proxy/nginx.conf): `location /media/` proxies
  to the API upstream (uploaded media is API-served; the frontend does not own
  it).
- [`deploy/catalog-import/`](deploy/catalog-import/README.md): explicit,
  idempotent, slug-keyed importer (`import-catalog.mjs`), data (`catalog.json`)
  and a host wrapper (`run-import.sh`).

Verification: `bash -n deploy.sh`; `docker compose config`; deploy helper tests
(`test_deploy_release.sh` 32, `test_deploy_google.sh` 14,
`test_resolve_release_manifest.py` 14) pass. No host change in this step.

Ready for review, not Human accepted.

## 2026-09-22

### D-005 release d005-v1 deployed (Google OAuth enabled) — Ready for review

Configuration-only release `d005-v1` deployed to `sokoladas-demo`, **reusing the
d004-v2 application images** (no rebuild). Infra `2cfbe5c` (Google wiring);
manifest `92052f1`; source `64cb8c6`.

- Applied state: `releaseId: d005-v1`, `previousReleaseId: d004-v2`; evidence
  `evidence/20260922T202401Z-d005-v1/` `finalStatus: success`.
- Migration: no pending migrations (schema unchanged).
- `/api/auth/capabilities` → `{"google":true}`; `GET /api/auth/google` → `302` to
  Google with `redirect_uri=https://sokoladas.eu/api/auth/google/callback`.
- Google OAuth smoke passed (fresh Google account; credentials-first convergence
  with no duplicate `User`; Google-first + password reset resolving to the same
  `User`); credentials/Turnstile/SMTP regression passed.
- Only the proxy publishes `80/443`; invited-access gate unchanged (disabled).
- No OCI/DNS/firewall/TLS change; no database volume destruction.

Ready for review, not Human accepted.

### Google OAuth staging wiring (D-005) — Ready for review

Wired the staging Google OAuth runtime configuration ahead of the `d005-v1`
release. Application behaviour is unchanged; this is staging configuration only.

- [`deploy/compose.yaml`](deploy/compose.yaml): `api` receives `GOOGLE_CLIENT_ID`
  and `GOOGLE_CALLBACK_URL` (required interpolation from host-only `google.env`)
  and `GOOGLE_CLIENT_SECRET_FILE=/run/secrets/google_client_secret`; the new
  `google_client_secret` secret resolves to
  `/etc/sokoladas-staging/secrets/google_client_secret` (owner app UID 10001, mode
  0400). The client secret is never rendered into an environment value.
- [`deploy/deploy.sh`](deploy/deploy.sh): sources and validates `google.env`, so a
  release cannot render a partial Google configuration (fail-fast); no other
  deployment behaviour changed.
- `deploy/google.env.example` (nonsecret template) and `.gitignore` (`google.env`).
- Docs: [`docs/deployment.md`](docs/deployment.md) and
  [`docs/application-deployment-contract.md`](docs/application-deployment-contract.md)
  record the Google env/secret model and that enabling Google needs **no web image
  rebuild** (availability is reported at runtime by the capability endpoint).

Verification: `docker compose config` shows the Google env/secret wiring, with
SMTP/Turnstile/DB/JWT unchanged, only the proxy publishing ports, and a fail-fast
when a required Google value is missing (`scripts/tests/test_deploy_google.sh`,
14 checks); existing resolver/deploy tests pass; `bash -n deploy/deploy.sh`. No
host or OCI change. Ready for review, not Human accepted.

### D-004 corrective release d004-v2 (Turnstile site-key fix) — Ready for review

Live registration on `d004-v1` failed with Cloudflare Turnstile error `400020`
(wrong public site key baked into the web image). Corrective immutable release
`d004-v2` deployed via the manifest-driven flow. Source `smshop` `64cb8c6`;
Images run `35764280629` attempt 3; infra `659a1cd`; manifest `348eac9`.

- Images: web `ghcr.io/marijustechin/smshop-web@sha256:b6f3936f…`, api
  `ghcr.io/marijustechin/smshop-api@sha256:b5ce59a6…` (both `linux/arm64`).
  d004-v1's `506ea172…`/`25c14d80…` pair is superseded.
- Applied state: `releaseId: d004-v2`, `previousReleaseId: d004-v1`; evidence
  `evidence/20260922T200020Z-d004-v2/` `finalStatus: success`.
- Migration: no pending migrations (schema unchanged).
- Turnstile: corrected public site key `0x4AAAAAAEzCtUXC4APc3rZV` baked into the
  served web bundle; the widget renders with no `400020`; API enforcement
  confirmed.
- SMTP/auth smoke (human, via Resend): register → verification email → verify →
  login → logout → forgot password → reset email → reset → login with the new
  password — all passed. Google not configured (`{"google":false}`).

Invited-access gate unchanged (disabled). No OCI/DNS/firewall/TLS change; no
database volume destruction. Ready for review, not Human accepted.

### D-004 staging deployment (updated auth + SMTP + Turnstile) — superseded by d004-v2

Deployed release `d004-v1` to `sokoladas-demo` via the manifest-driven flow
(`sudo ./deploy.sh release d004-v1`), human-executed with interactive sudo.
Source `smshop` commit `64cb8c6`; Images run `35764280629` attempt 2; infra
commit `7412851` (Turnstile secret wiring).

- Images: web `ghcr.io/marijustechin/smshop-web@sha256:506ea172…`, api
  `ghcr.io/marijustechin/smshop-api@sha256:25c14d80…` (both `linux/arm64`).
- Applied state `state/applied.json` → `releaseId: d004-v1`
  (`previousReleaseId: null`); evidence `evidence/20260922T192608Z-d004-v1/`
  `finalStatus: success`.
- Migration: `prisma migrate deploy` → "No pending migrations to apply" (schema
  unchanged; forward-only).
- Health/smoke: all containers healthy; only proxy publishes 80/443; apex `200`;
  HTTP→HTTPS `308`; www→apex `308`; `/health/ready` `200`; unauthenticated
  `/api/auth/me` `401`; ACME probe `404`.
- Turnstile enforced: host secret wired via `TURNSTILE_SECRET_KEY_FILE`; the
  public site key is present in the deployed web bundle; unauthenticated
  register → `403 TURNSTILE_REQUIRED`. Google is not configured
  (`capabilities` → `{"google":false}`).
- SMTP: host-only Resend `smtp.env` staged; `smtp_password` mounted
  (`SMTP_PASSWORD_FILE`).

Limitations: the end-to-end real-email/auth smoke (register → verification email
→ verify → login/reset via Resend) requires a real Turnstile challenge and
mailbox access and was not automated — it remains a human manual check. The
invited-access gate is left disabled (unchanged). No OCI/DNS/firewall/TLS
change; no database volume destruction. Ready for review, not Human accepted.

### Turnstile secret wired into the staging API — Ready for review

Minimal infrastructure wiring so the already-provisioned host secret is actually
consumed by the API container (D-004 precondition; no deployment).

- [`deploy/compose.yaml`](deploy/compose.yaml): the `api` service now receives
  `TURNSTILE_SECRET_KEY_FILE=/run/secrets/turnstile_secret_key` and the
  `turnstile_secret_key` secret; the top-level secret resolves to
  `/etc/sokoladas-staging/secrets/turnstile_secret_key` (owner app UID 10001, mode
  0400). The value is never rendered into an environment variable; DB/JWT/SMTP
  wiring is unchanged.
- Docs: [`docs/deployment.md`](docs/deployment.md) records the public build-time
  site key vs the host-only secret, the mount, and ownership/mode;
  [`docs/application-deployment-contract.md`](docs/application-deployment-contract.md)
  names the staging secret file for `TURNSTILE_SECRET_KEY_FILE`.

Verification: `docker compose config` (with safe dummy values + the example
manifest) renders `TURNSTILE_SECRET_KEY_FILE=/run/secrets/turnstile_secret_key`,
lists the secret under `api.secrets`, resolves the top-level secret to the host
path, and shows only `proxy` publishing ports; `bash -n deploy/deploy.sh`;
existing resolver/deploy tests pass. No host or OCI change. Ready for review, not
Human accepted.

### Manifest-driven deployment hardening (ARCH-004) — Ready for review

Extended [`deploy/deploy.sh`](deploy/deploy.sh) into a manifest-driven release
workflow (Model C: human-authorized, human-executed). No live change and no
deployment.

- `release <release-id>` loads and validates `releases/<release-id>.json` (schema
  version, release id, source commit, immutable `@sha256:` refs, `linux/arm64`
  platform), stages the host-only `images.env` via the resolver, validates Compose
  and port isolation, pulls images before touching running services, starts the
  DB, runs the migration explicitly (aborting before starting the app on failure),
  starts API/frontend/proxy/certbot, then runs health/smoke checks. Applied state
  and success evidence are written only after success.
- Host-only applied state `/opt/sokoladas-staging/state/applied.json` (`releaseId`,
  `appliedAt`, `appliedBy`, source commit, web/API refs, infra commit,
  `previousReleaseId`), written atomically only after success; history under
  `state/history/`. Never committed, no secrets.
- `rollback <release-id|previous>` restores an explicitly approved previous
  release, recreating only `frontend`/`api`, failing closed when no target is
  recorded, never running destructive database actions, and warning that the schema
  is not reverted. Replaces the fragile `images.env.prev` model.
- Non-destructive health/smoke checks: `compose ps`, internal proxy/frontend/API
  readiness, an only-the-proxy-publishes assertion, and public apex/redirect/ACME/
  unauthenticated-401 checks (`SOKOLADAS_SKIP_PUBLIC=1` to skip public checks). No
  data is created.
- Deployment evidence under `/opt/sokoladas-staging/evidence/<timestamp>-<id>/`
  (manifest, generated `images.env`, compose/migration/health logs, `summary.txt`
  with `finalStatus`), retained on failure. Non-secret only.
- Resolver now also rejects a non-`linux/arm64` platform when present.

Verification: `bash -n deploy/deploy.sh`; `scripts/tests/test_deploy_release.sh`
(32 checks covering manifest/state/rollback/health plus success and failure paths,
no DB-volume-destructive command, no Docker socket, no SSH/passwordless access);
resolver tests 14/14; `docker compose config` unchanged/valid. No host or OCI
change. Ready for review, not Human accepted.

### Immutable release manifest convention and digest resolver — Ready for review

Added the metadata half of the approved Model C deployment architecture
(human-authorized, human-executed; no GitHub Actions SSH and no deploy
credentials). No live change and no deployment.

- `deploy/releases/README.md` documents three distinct layers: the **build
  manifest** produced by the `smshop` `Images` workflow, the **approved staging
  release manifest** committed here, and the host-only **applied state**. A
  clearly illustrative `deploy/releases/example-release.json` documents the
  schema (real published `070e680` digests; explicitly never applied).
- `scripts/resolve_release_manifest.py` deterministically turns an approved
  manifest into a host-only `images.env` containing exactly `WEB_IMAGE` and
  `API_IMAGE`. It accepts only immutable `@sha256:` references and rejects
  mutable tags, malformed registry references, missing entries and unsupported
  schema versions; it performs no network access.
- `scripts/tests/test_resolve_release_manifest.py` covers the valid path plus
  mutable-tag, missing-digest, short-digest, malformed-ref, wrong-schema,
  missing-image and malformed-JSON rejection (12 tests).
- `docs/deployment.md` records the manifest/resolver convention.

Verification: resolver unit tests pass (12/12); the resolver output was
generated from the committed example; `docker compose config` still renders
unchanged (only the proxy publishes `80`/`443`). No host or OCI change.

Limitations: this prepares metadata only. `deploy.sh` is unchanged and does not
yet consume a manifest; applied-state tracking and manifest-driven deploy are
ARCH-004. Review status: Ready for review, not Human accepted. No push.

### Newer application image digests recorded (not deployed) — Ready for review

Recorded the newer immutable `linux/arm64` application images published by the
application repository after the authentication convergence work: web
`ghcr.io/marijustechin/smshop-web@sha256:74e39c38…` and api
`ghcr.io/marijustechin/smshop-api@sha256:e92294ad…`, source commit `070e680`
(Images run `35754237865`, CI run `35754237630`), in
[docs/application-deployment-contract.md](docs/application-deployment-contract.md).
Platforms verified via the public GHCR manifest index (`linux/arm64`). No host or
OCI change; the running `d002-v1` release is unchanged. Deploying these images
(and the SMTP/egress preparation from 2026-09-18) requires a separate explicit
authorization. Ready for review, not Human accepted. No push.

## 2026-09-18

### Staging SMTP wiring and API egress prepared — Ready for review

Wired the reconciled SMTP interface into the Section 7 Compose model so the API
can send transactional email once the staging provider values are supplied. No
live change and no deployment.

- `deploy/compose.yaml`: the `api` service now receives `SMTP_HOST`, `SMTP_PORT`,
  `SMTP_SECURE`, `SMTP_USER`, `MAIL_FROM` (required `${VAR:?…}` interpolation),
  `SMTP_PASSWORD_FILE=/run/secrets/smtp_password`, and the new `smtp_password`
  file secret (`/etc/sokoladas-staging/secrets/smtp_password`). The API joins a
  new outbound-only `egress` bridge network (not internal, no published ports);
  `app` and `db` remain internal and PostgreSQL stays private.
- `deploy/smtp.env.example` (new, nonsecret template) and `.gitignore`
  (`smtp.env`, `images.env`, `images.env.*` host-only) keep provider values out
  of Git. `deploy/deploy.sh` now sources `smtp.env` and fails `validate` when any
  SMTP setting is missing.
- Documentation: `docs/deployment.md` records the SMTP secret/env model, the
  egress network, and its security implications (the API gains unrestricted
  outbound Internet; no per-provider allowlist); it also reconciles the stale
  `session_signing_key` secret row to `jwt_access_secret`.
  `docs/application-deployment-contract.md` marks the SMTP/egress fields as
  prepared; `TODO.md` §7 narrows the remaining work to supplying values,
  DNS/SPF/DKIM, and a separately authorized deploy.

Why: registration could not deliver verification email on staging because no
SMTP was configured and the API had no outbound path. The application side was
already implemented and is now locally real-email-verified (registration,
verification, resend, password recovery) against the administrator's SMTP
account; this entry prepares the infrastructure half only.

Verification: the Compose model was rendered with placeholder image digests and
SMTP values (`docker compose config`) to confirm required interpolation,
`SMTP_PASSWORD_FILE`, and that only the proxy publishes `80`/`443`
(`api`/`db`/`frontend` publish nothing; `app`/`db` internal). `deploy.sh` shell
syntax was checked. The change was **not** applied to the host.

Limitations: not deployed; no live SMTP send from the staging host; egress is
unrestricted (no destination allowlist); the provider's DNS/SPF/DKIM
authorization and the secret file are not yet provided. Review status: Ready for
review, not Human accepted. No commit or push is implied.

## 2026-09-15

### D-002 first staging deployment executed and verified — Ready for review

Deployed the verified application to `sokoladas-demo` for the first time, behind the existing Nginx/TLS edge, using the reconciled `deploy/` configuration. New release `/opt/sokoladas-staging/releases/d002-v1` (Compose project `sokoladas-staging`). Immutable images pulled and verified `linux/arm64`: web `ghcr.io/marijustechin/smshop-web@sha256:ca585562…`, api `ghcr.io/marijustechin/smshop-api@sha256:eab3ee00…`; nginx/certbot/postgres pinned by digest.

Provisioned the seven root-managed secret files under `/etc/sokoladas-staging/secrets/` (values never recorded; ownership per consumer: postgres UID 999, app UID 10001, nginx 101; mode 0400). Initialized PostgreSQL 18 with separate `sokoladas_migration` (schema DDL) and `sokoladas_app` (DML only) roles; the application runtime was proven unable to perform DDL. Applied the single migration `20260913164639_add_authentication_domain` (exit 0, idempotent on re-run). Cut over the proxy from maintenance to application routing while preserving the `letsencrypt`/`acme_webroot` volumes and the trusted certificate (valid to 2026-12-07, both SANs).

Verification (public HTTPS): apex serves the application `200`; `/api/auth/me` unauth `401`; HTTP→HTTPS `308`; `www`→apex `308`; ACME path `404`; only proxy publishes `80/443` (`3000/3001/5432` private). Auth E2E: registration `201`; unverified login `403 EMAIL_NOT_VERIFIED`; verified staging test user login `200`; `/api/auth/me` `200`; refresh cookie rotation (old token replay `401`); logout `204`; post-logout refresh `401`; cookie `HttpOnly; Secure; SameSite=Lax; Path=/api/auth; Max-Age=604800`. Persistence: full stack `--force-recreate` returned all healthy with data and migration intact and login working; a database-only restart left the API healthy (D-001 DB-reconnect concern did not reproduce under `docker restart`). Repeatability: `deploy.sh deploy` re-run exited `0`.

Limitations: a forced long database outage to independently exercise pool reconnection was not performed; no destructive rollback was executed (rollback boundary: revert the proxy to `section6-https-v1` to restore maintenance, and/or stop `api`/`frontend`; schema is forward-only). No OCI/DNS/firewall/SSH changes were made. Root task coordination: `../tasks/current/D-002-first-oracle-staging-deployment.md`. No commit or push.

### D-002 deployment configuration reconciled and locally validated — Ready for review (not deployed)

Prepared the first live staging deployment configuration against the D-001 reconciled application runtime contract. Reconciled [`deploy/compose.yaml`](deploy/compose.yaml): `api` now receives `NODE_ENV=production`, `PORT=3001`, `WEB_ORIGIN`, and `DB_HOST`/`DB_PORT`/`DB_NAME`/`DB_USER=sokoladas_app` with file-backed `DB_PASSWORD_FILE` and `JWT_ACCESS_SECRET_FILE`; `migrate` receives the same components with the separate `sokoladas_migration` role; `session_signing_key` was replaced by `jwt_access_secret`; the frontend sets `NODE_ENV=production`; and `postgres:18` is pinned by immutable digest. Updated [`deploy/db/init/00-create-roles.sh`](deploy/db/init/00-create-roles.sh) to grant the migration role `CREATE`/`USAGE` on schema `public` and the runtime role `USAGE` only, with default privileges for migration-created objects (this gap exists because PostgreSQL 15+ no longer grants `PUBLIC` CREATE on `public`).

Verification was repository-local and disposable: `docker compose config` passes with a digest-pinned `images.env` and renders the exact reconciled environment/secrets; the DB grants path was validated against a disposable PostgreSQL 18 using the published API image (`ghcr.io/marijustechin/smshop-api@sha256:eab3ee…`) — migration exited 0 as `sokoladas_migration`, the runtime role could DML but not DDL, and script syntax checks passed. Read-only host preflight and the public edge (maintenance 503, correct redirects, ACME path, only 22/80/443 public) were confirmed.

No live change was made: the deployment itself (release staging, secret provisioning, image pull, DB initialization, migration, stack startup, proxy activation, end-to-end verification) requires interactive human sudo and remains pending. Root task coordination: `../tasks/current/D-002-first-oracle-staging-deployment.md`. No commit or push.

## 2026-09-09

### Single-authoritative contract ownership documented — Ready for review

Clarified in [docs/application-deployment-contract.md](docs/application-deployment-contract.md) that this file is the single authoritative deployment contract: the application repository keeps no local copy (its stale duplicate was removed in a coordinated cross-repository change) and reads this document from the parent workspace for context. Document ownership does not give infrastructure unilateral ownership of application-side decisions — the application repository supplies its own runtime requirements/facts (the C fields), while this repository records and consumes the reconciled interface. Documentation only; no deployment behavior, Compose model, Section 7 state, or contract content was otherwise changed.

### Section 7 deployment foundation prepared — Ready for review

Resumed Section 7 using the application repository's Human-accepted initial scaffold, whose runtime facts are now confirmed: `linux/arm64`, frontend port 3000, API port 3001, `/api/*` owned by the API, `GET /health/ready` readiness for both services, runtime UID:GID 10001:10001, stateless/disposable frontend and API, foreground processes with graceful SIGTERM and no in-container supervisor, migrations reusing the API image via `prisma migrate deploy`, and PostgreSQL 18.

Reconciled [docs/application-deployment-contract.md](docs/application-deployment-contract.md): added a "Confirmed application runtime facts" table, marked the B defaults confirmed versus infra-owned, and split C into "awaiting application implementation" (real image digests, env/secret names, writable paths, API readiness semantics) and "product-dependent, unresolved" (egress, uploads, additional secrets). Historical accepted decisions were not rewritten.

Prepared the infra-side foundation in [`deploy/`](deploy/): a full-stack Compose model (`compose.yaml`) with proxy/frontend/api/db/migrate/certbot on the accepted edge/app/db networks, `pg_data` volume, no public frontend/API/PostgreSQL ports, `WEB_IMAGE`/`API_IMAGE` supplied via `images.env` (with `deploy.sh` refusing non-digest references), file-based secret mounts, infra-owned health checks and dependency ordering, and a first-boot PostgreSQL role-creation script; an app-routing Nginx config (`deploy/proxy/nginx.conf`) that forwards `/api` to the API and everything else to the frontend; and a `deploy/deploy.sh` with preflight/validate/migrate/deploy/health/rollback, where rollback re-selects previous digests and explicitly does not revert database migrations. Added [docs/deployment.md](docs/deployment.md) recording the secret-delivery structure/permissions, GHCR read-only authentication (no credentials), the PostgreSQL persistence model, migration ordering and rollback limitations, and the verification boundaries. Updated TODO (Section 7) and README (file table).

Verification was repository-local only: Compose parsing, Bash/sh syntax, and whitespace/secret scans. No application images, no production secrets, no live server change, no commit or push. The following remain unverifiable until the application supplies digests/schema: real ARM64 image pull, real application startup, migration execution, frontend/API health through Nginx, a clean deploy, and final public-port isolation.

## 2026-09-08

### Section 7 application deployment contract and image delivery prepared — Ready for review

Prepared [docs/application-deployment-contract.md](docs/application-deployment-contract.md) (design only; no deployment, no application source access). It records the interface between this repository and the future application repository in three clearly separated categories: **(A) accepted infrastructure decisions** (GHCR; GitHub Actions + Buildx; prebuilt `linux/arm64` images; no builds on the Oracle host; deployment by immutable OCI digest; accepted edge/app/db networking; Nginx TLS termination; infrastructure-owned PostgreSQL runtime; file-based secret delivery; no direct public frontend/API/PostgreSQL publication), **(B) proposed application contract defaults** (ports 3000/3001, `/health/ready`, UID 10001, `/api` ownership — recommended, explicitly not final facts until the application accepts them), and **(C) application-owned open fields** (image digests, migration command, environment/file-secret names, writable paths, persistent-storage and egress requirements, graceful-shutdown confirmation). It adds an explicit ownership/boundary section: the application repository owns source, Dockerfiles, migrations, health implementation/tests and image builds; this repository owns Compose/runtime config, digest pins, Nginx routing, PostgreSQL runtime, secret provisioning and deployment/rollback; application CI builds/publishes images but does not receive production SSH credentials or auto-deploy in the initial model.

The image delivery section keeps GHCR + GitHub Actions/Buildx + ARM64-only + digest pinning as the recommended initial model, and a proposed (not implemented) Compose skeleton is included. Ports, health paths, migration commands, UIDs and secret names remain open fields rather than final facts; section C lists the nine blockers. Updated README (file table) and TODO (Section 7 pointer). No Compose or application files were created, no live access, no commit or push.

### Section 4 Docker host reconciled and closed — Human accepted

Reconciled Section 4, which the earlier acceptance (commit `228ed18`) had left open for one deferred verification item: "verify container forwarding/NAT and Docker-published ports with OCI rules for the actual deployment; keep direct application/database ports private; recheck after any authorized firewall reload/reboot before claiming persistence." Later Section 6 evidence satisfies each part: Docker port publication on TCP 80/443 was exercised and externally verified (bootstrap DNAT/publication counters and the HTTPS `nat DOCKER` DNAT rules to `172.18.0.2`), no unintended public Docker ports appeared (TCP 111/3000/3001/5432 closed throughout, only the reviewed proxy publishing 80/443), and a controlled reboot confirmed Docker/containerd enabled+active, `restart: unless-stopped` containers auto-returning with 80/443 restored, and saved firewall/`sshd`/`InstanceServices` unchanged. Marked Section 4 closed / Human accepted; the remaining application/database port-privacy check belongs to the future application deployment in Section 7. No live inspection or configuration change was performed to close this documentation. No push.

### Section 6 domain, DNS and HTTPS accepted and closed — Human accepted

Marijus explicitly accepted the complete Section 6 implementation on 2026-09-08, superseding the earlier Ready-for-review statuses: reserved public IPv4 and DNS, the HTTP bootstrap, staging-CA and production Let's Encrypt issuance, HTTPS activation with canonical apex/www redirects and maintenance 503, the containerized renewal loop and hourly certificate watcher, the isolated certificate replacement/reload test, and the reboot-persistence verification. Two operational follow-ups are explicitly preserved and are neither implementation blockers nor unfinished Section 6 work: (1) the first real on-schedule Let's Encrypt production renewal before the current certificate expires on 2026-12-07, and (2) the reserved OCI public IPv4 pricing/status follow-up (tracked in the README open decisions). No application deployment and no Section 7 work is authorized by this acceptance. No push.

### Section 6 reboot persistence verified — Section 6 closed (Ready for review)

Performed the approved controlled reboot of `sokoladas-demo` (human-assisted) and verified persistence end-to-end. Before-reboot baseline and after-reboot results match: the SSH host identity remained `SHA256:Qt7o7y7xOUccDssX6R5xGkOfQ0oKGaEYnQlsZ+0usLI`; the served certificate was unchanged (`CN=sokoladas.eu`, Let's Encrypt CN=YE2, 2026-09-08 → 2026-12-07, fingerprint `B9:5E:66:66…`); the saved firewall files `rules.v4`/`rules.v6` and `sshd -T` hashes were byte-identical; the Oracle `InstanceServices` chain was intact; Docker and containerd were enabled/active and the proxy (healthy) and certbot containers auto-returned with `0.0.0.0:80`/`443` restored, including the `nat DOCKER` DNAT rules to `172.18.0.2`. Externally after reboot: apex HTTPS 503, www 308, HTTP 308, ACME 404, TCP 443 reachable, TCP 111/3000/3001/5432 closed, fresh SSH succeeded.

Section 6 (Domain and HTTPS) is closed — implementation complete and verified, Ready for review. A real on-schedule Let's Encrypt renewal (next due before 2026-12-07) and ongoing reserved-IPv4 pricing remain operational follow-ups and are not claimed as verified here. No application deployment, no OCI/DNS/firewall change, no commit or push.

### Section 6 isolated certificate replacement/reload test executed and verified — Ready for review

Executed the reviewed isolated watcher test (human-assisted) using [compose.certtest.yaml](https/compose.certtest.yaml) and the same `run-proxy`/`check-certificate`/`nginx.conf`. The test project published no host ports (`PortBindings {}`) and started with self-signed cert A: the initial fingerprint `6411cc95…` matched A's pair, and the isolated endpoint served A (`E3:80:E3:B1…`). Replacing the full pair with cert B produced the expected path — fingerprint change detected → `nginx -t` success → `nginx -s reload` → new fingerprint `231eee95…` recorded → served cert changed to B (`E8:5A:FF:65…`). Installing the mismatched pair (B certificate + A key) produced change detection then `nginx -t` failure (`key values mismatch`, exit 1) with no reload, the recorded fingerprint remaining B and the served certificate remaining B.

Cleanup removed the container and network and deleted the state directory. Two transient shell issues occurred and were corrected: an SSH reconnect lost `$TEST_IP`, so one "served cert" check hit the production proxy (`B9:5E:66:66…`, the production certificate) instead of the test proxy; and a `down` with an empty release path failed once before being rerun correctly. After cleanup: production proxy healthy, Certbot renewal loop running, external apex HTTPS 503 / www 308 / HTTP 308 / ACME 404 correct, fresh SSH succeeds, no new public listener or Docker publication, and no leftover certtest container/network.

This proves the complete watcher path for a locally replaced pair (detection, `nginx -t` gating every reload, an actual reload, stable-pair recording, rejection of an invalid pair). It does not prove a real Let's Encrypt renewal (ACME/HTTP-01/cadence) or reboot persistence. No reboot, no production certificate-state change, no ACME request, no OCI/firewall/application change, no commit or push.

### Section 6 isolated certificate replacement/reload test designed — Ready for review (not executed)

Prepared, for review only, the smallest safe isolated test that proves the complete proxy watcher path without a second Let's Encrypt certificate, without touching production certificate state, and without public exposure. Added [compose.certtest.yaml](https/compose.certtest.yaml) (separate `sokoladas-certtest` project, no published ports, the same reviewed `run-proxy`/`check-certificate`/`nginx.conf` via read-only binds, isolated host state dirs) and documented the procedure in [docs/https-runbook.md](docs/https-runbook.md) §8: generate two self-signed certificates, verify the initial fingerprint and served certificate, perform a valid replacement and observe `nginx -t` → reload → new fingerprint, then a mismatched pair and observe `nginx -t` failure with no reload and unchanged fingerprint/state, followed by full teardown.

Documented what the test proves (fingerprint change detection, `nginx -t` gating every reload, an actual reload changing the served certificate, stable-pair recording, rejection of an invalid pair) and what it cannot prove (a real Let's Encrypt renewal, reboot persistence, the mid-reload race guard, full-chain parsing nuances). Verification: Compose parsing of the test manifest and documentation review. No execution, no reboot, no OCI/firewall/application change, no commit or push.

### Section 6 production renewal-loop startup and verification — Ready for review

Started the production Certbot renewal-loop service (human-assisted). The `certbot` container runs the reviewed `run-renewal` loop; its first cycle completed without error ("certbot renewal loop starting" → "certbot renewal cycle succeeded"; certificate not yet due, `expires on 2026-12-07 (skipped)`, no renewals attempted). A coordinated production-manifest `certbot renew --dry-run --non-interactive` reported "all simulated renewals succeeded". The proxy's `check-certificate` watcher reported "unchanged" (exit 0) against the currently served certificate, so no reload was attempted. The certbot container only exposes (does not publish) 80/443; only the proxy publishes `0.0.0.0:80`/`443`, and no host listener was added.

Post-check: apex HTTPS 503, HTTPS www 308 to apex, HTTP apex 308, ACME HTTP-01 path 404, TCP 443 reachable, fresh hostname SSH succeeds. No reboot, no OCI/firewall change, no application deployment, no commit or push. Ready for review, not Human accepted. Verified here: loop startup, first-cycle success, renewal dry-run, unchanged-path watcher. Not proven: an actual production certificate replacement and the reload path (not exercised without a reviewed isolated valid-certificate test), and reboot persistence.

### Section 6 HTTPS activation executed and verified — Ready for review

Activated HTTPS (human-assisted). The first activation attempt crashed because `run-proxy` used `#!/bin/bash`, which `nginx:alpine` lacks: `exec /usr/local/bin/run-proxy` returned "no such file or directory" (exit 255), putting the proxy in a restart loop. HTTP was restored via the reviewed rollback, then `run-proxy` was corrected to POSIX `sh` (and `set -euo pipefail` → `set -eu`); `run-renewal` was converted to POSIX `sh` for the same reason (jitter via `date +%s`). After the fix, the one-shot `nginx -t` validated the full HTTPS config against the production certificate, and the proxy was recreated publishing `0.0.0.0:80:80` and `0.0.0.0:443:443`, healthy, with only sshd (22) and docker-proxy (80/443) listening.

Marijus added the approved stateful OCI IPv4 TCP 443 rule (0.0.0.0/0), preserving existing rules. External verification passed: `https://sokoladas.eu/` returns 503 with the production certificate (CN=sokoladas.eu, Let's Encrypt CN=YE2, 2026-09-08 → 2026-12-07, SANs sokoladas.eu + www.sokoladas.eu); `https://www.sokoladas.eu/...` returns 308 to the same path/query on the apex; HTTP apex/www return 308 to the canonical HTTPS apex; the ACME HTTP-01 path returns 404 (not redirected); TCP 443 is reachable; TCP 111/3000/3001/5432 remain closed; fresh hostname SSH succeeds.

No renewal-loop startup, no application deployment, no further OCI/firewall changes, no commit or push. Ready for review, not Human accepted; the production renewal loop and reboot-persistence verification remain separate gates.

### Section 6 production certificate issuance executed and verified — Ready for review

Executed the approved production-issuance gate only (single attempt, human-assisted sudo). Issued one Let's Encrypt production certificate named `sokoladas.eu` using the accepted containerized Certbot webroot model against the production `sokoladas-staging_letsencrypt` volume and the existing HTTP bootstrap webroot: `certbot certonly --non-interactive --agree-tos --email <owner-supplied> --server https://acme-v02.api.letsencrypt.org/directory --webroot -w /var/www/acme --cert-name sokoladas.eu -d sokoladas.eu -d www.sokoladas.eu`.

Verification: `certbot certificates` shows `sokoladas.eu` with identifiers `sokoladas.eu www.sokoladas.eu` and expiry 2026-12-07 (`VALID: 89 days`, no staging marker); x509 inspection reports subject `CN=sokoladas.eu`, issuer `CN=YE2,O=Let's Encrypt,C=US`, validity 2026-09-08 → 2026-12-07, and SANs exactly `sokoladas.eu` and `www.sokoladas.eu`; the `live/sokoladas.eu` symlinks (`fullchain.pem`/`privkey.pem`/`cert.pem`/`chain.pem`) are present. `docker volume ls` now lists `sokoladas-staging_letsencrypt` alongside the separate `sokoladas-staging_letsencrypt_staging` and `acme_webroot`. The private key was not printed or captured.

The HTTP bootstrap remained healthy externally (apex/www 503, missing-token 404), fresh SSH succeeded, and TCP 443 still timed out. No proxy recreation, no TCP 443 publication, no OCI 443 ingress, no HTTP→HTTPS redirect activation, no renewal-loop startup, no commit or push. Ready for review, not Human accepted; HTTPS activation (candidate `nginx -t`, proxy 443, OCI 443, redirects) and the renewal loop remain separately authorized later groups.

### Section 6 staging-CA issuance gate executed and verified — Ready for review

Executed the approved staging-CA gate only, human-assisted (agent: local, registry and non-privileged SSH checks; Marijus: all sudo steps). Staged the reviewed `https/` artifacts to `~/section6-https-review` (local↔remote SHA-256 matched all 7 files), installed root-owned to `/opt/sokoladas-staging/releases/section6-https-v1`, captured baseline evidence under `/root/section6-https-v1-evidence` (saved/runtime IPv4/IPv6, INPUT/OUTPUT/InstanceServices, listeners, sshd -T), pulled both pinned images and confirmed `linux/arm64`, and validated both Compose manifests (production and staging override).

Issued a Let's Encrypt **staging** certificate with the isolated `sokoladas-staging_letsencrypt_staging` volume and the shared webroot: `certbot certonly --webroot -w /var/www/acme --cert-name sokoladas.eu -d sokoladas.eu -d www.sokoladas.eu` against the staging directory, using an owner-supplied contact email. Verification: `certbot certificates` reports both SANs (`sokoladas.eu`, `www.sokoladas.eu`), expiry 2026-12-07 and the `INVALID: TEST_CERT` staging marker; `renew --dry-run` reported all simulated renewals succeeded; `docker volume ls` lists only `sokoladas-staging_acme_webroot` and `sokoladas-staging_letsencrypt_staging`, so production `sokoladas-staging_letsencrypt` remains untouched; the running HTTP bootstrap stayed healthy externally (apex/www 503), fresh SSH succeeded, and TCP 443 still timed out.

No production issuance, no TCP 443 publication, no OCI 443 ingress, no proxy replacement and no renewal-loop startup occurred. No commit or push. This gate is Ready for review, not Human accepted; production issuance and HTTPS activation remain separately authorized later groups.

### Section 6 certificate, HTTPS and renewal implementation prepared — Ready for review

Prepared the remaining Section 6 group (certificate issuance, HTTPS activation, renewal) for review only. No live, OCI, DNS or SSH action, and no commit or push.

Added the `https/` release artifacts: a proxy+certbot [Compose manifest](https/compose.yaml) publishing only 80 and 443, a [staging-CA override](https/compose.ca-test.yaml) that replaces only Certbot's `/etc/letsencrypt` source with a disposable `sokoladas-staging_letsencrypt_staging` volume, nonsecret [image pins](https/images.env), the full [HTTP/TLS Nginx config](https/proxy/nginx.conf) (HTTP 308-to-apex except ACME, HTTPS apex 503, HTTPS www 308, unmatched-host 444), a [run-proxy](https/proxy/run-proxy) wrapper that preflights `nginx -t` before starting Nginx and runs Nginx as its only child with an inline one-shot hourly certificate-change checker (check failures logged and retried next interval; only Nginx termination exits the container), an independently testable [check-certificate](https/proxy/check-certificate) fingerprint/reload operation, and a [run-renewal](https/certbot/run-renewal) 12-hour Certbot loop with jitter. Pinned `certbot/certbot:v5.8.0` (multi-arch incl. linux/arm64) from public registry metadata; Nginx pin reused from the accepted bootstrap.

Applied two owner-directed implementation corrections before live approval: (1) an explicit `nginx -t` preflight in `run-proxy` so the container fails before starting Nginx on an invalid configuration/certificate state; (2) reconciled the run-proxy comments and documentation with the actual simple one-shot hourly checker lifecycle — certificate-check failures are non-fatal, logged and retried next interval, and only unexpected Nginx termination exits the container, with no separate checker daemon. The accepted Section 5 wording was corrected to match.

Wrote an exact [HTTPS runbook](docs/https-runbook.md) covering image/config validation, staging-CA issuance with isolated state, production issuance, candidate `nginx -t` validation with no published ports, ordered activation (proxy 443 before OCI 443), external/certificate/redirect/negative-port verification, renewal dry-run and certificate-change test, and a scoped rollback that withdraws only the OCI 443 rule and proxy 443 publishing. Updated the [Section 6 plan](docs/domain-https-plan.md), TODO and README to mark the group prepared-but-unexecuted.

Verification: Compose parsing for both manifests (including the staging override's volume replacement), Bash/sh syntax and exec bits for the three scripts, and documentation links/whitespace. Certbot image entrypoint/state-path facts were read from registry metadata; the Certbot pin still requires a linux/arm64 pull check and the config still requires a real `nginx -t` after issuance. No issuance, TLS, renewal, reboot or rollback test is claimed. This entry is Ready for review, not Human accepted.

### Section 6 HTTP bootstrap implemented and verified — Ready for review

Completed the approved human-assisted TCP-80-only bootstrap: human OCI ingress addition and pinned ARM64 Nginx deployment, with no host INPUT/persistent-policy changes. External apex/www token 200, maintenance 503 and missing-token 404 passed; fresh hostname SSH succeeded, TCP 80 connected, and TCP 443/111/3000/3001/5432 timed out from the Mac. Docker DNAT and publication ACCEPT counters increased from zero to 13 packets; FORWARD processed 126 packets through Docker chains with empty DOCKER-USER and unchanged terminal REJECT count. Final saved-policy, INPUT/OUTPUT/InstanceServices and SSH comparisons passed; proxy healthy, only port 80 published. Human removed the documented token; both URLs returned 404 at 13:06:18 UTC.

Reconciled inventory, README, plan and runbook; removed the completed bootstrap TODO while retaining TLS, renewal, future exposure and reboot verification. Fixed runbook SSH stdin handling for scripted checks. OCI screenshot attachment/egress visibility and source-specific probe limits remain explicit. No Certbot, TLS, application deployment, reboot or rollback test; Section 6 remains open. All privileged/live mutations were human-executed; no additional live action, commit or push. Local documentation/whitespace and helper syntax checks accompany this review; human acceptance remains pending.

### Section 6 local HTTP and OCI TCP 80 evidence — bootstrap verification pending

Recorded human apex/www token, maintenance 503 and missing-token 404 results. OCI screenshot shows four ingress rules including the approved stateful TCP 80 addition and existing SSH/ICMP, with no TCP 443. Description/OCID/attachment/egress visibility limits remain explicit. External forwarding verification and token cleanup are still required; no agent live action, commit or push.

### Section 6 human proxy startup and structural firewall gate — bootstrap incomplete

Recorded healthy Nginx bootstrap, only IPv4 port 80 publishing, edge 172.18.0.2, matching Docker DNAT/publication-specific forwarding rules and accepted bounded logs. Human comparisons establish unchanged saved host policy, INPUT/OUTPUT/InstanceServices and effective SSH policy. No structural mismatch with reviewed model; external traversal remains unverified until the later OCI/request/counter gate. No TCP 443, Certbot or application deployment. Token and OCI steps pending; no agent live execution, commit or push.

### Section 6 human image/config validation — bootstrap incomplete

Human evidence verifies the pinned Nginx linux/arm64 image, successful configuration test, Nginx 1.30.4/aarch64 and wget/grep availability. Compose created edge (bridge, IPv6 disabled, noninternal, no options) and the ACME volume; temporary validation containers were removed. No published proxy or OCI ingress change evidenced yet. Runtime forwarding and external checks remain pending; no agent live execution, commit or push.

### Section 6 human file staging — execution evidence; bootstrap incomplete

Recorded human creation of the root-owned section6-http-v1 release and root-only baseline evidence directory. Uploaded/release recursive comparisons and Compose parsing succeeded. Image/runtime validation, proxy startup, OCI TCP 80 and external verification remain pending. No firewall/SSH changes or agent live execution; no commit or push.

### Section 6 human privileged preflight — evidence recorded; execution incomplete

Reviewed human interactive-sudo output at 12:06:32 UTC: expected INPUT, empty DOCKER-USER, Docker jumps before FORWARD REJECT, no published DNAT, no containers/volumes or web listeners, accepted Docker logging and saved host policy. No material enforcement mismatch found. Preserved runtime-versus-saved Docker distinctions and pager-output limitation. Proceeding only to evidence/file staging; no deployment or OCI change verified. No agent live execution, commit or push in this evidence review.

### Section 6 authorized bootstrap preflight evidence — Ready for review; execution incomplete

Recorded successful strict-key SSH through sokoladas.eu at 12:00:17 UTC, sokoladas-demo/aarch64 identity, and marijus sudo requiring interactive authentication. Readable Docker logging configuration and service unit ordering were inspected. Execution awaits scoped sudo/recovery access and human coordination of the OCI Console step; no OCI connector/CLI/config is available here. No bootstrap files copied, images pulled, containers/tokens created, firewall/service changes, commit or push. TODO remains unfinished; this entry records preflight evidence, not completed implementation. Local Compose parsing, shell syntax and whitespace checks passed.

### Section 6 Docker enforcement and TCP-80-only correction — Ready for review

Revised bootstrap exposure to one stateful OCI TCP 80 addition and deliberate Docker port-80 publication. Removed unnecessary host INPUT mutations and all advance TCP 443 permissions. Existing host/netfilter-persistent policy stays unchanged; helpers now only read/compare and reject retired add/remove operations. Documented the recorded DNAT/FORWARD path, proposed OCI plus Docker controls versus custom DOCKER-USER policy, limitations and required actual rule/counter verification. No broad FORWARD permit, Oracle or Docker chain edits.

Updated runbook/plan, verification and rollback: only bootstrap OCI TCP 80 and proxy publication are withdrawn; no manual host policy restoration. TCP 443 is a later HTTPS approval. Compose/Nginx behavior preserved. Local syntax, parsing, read-only comparison/refusal and documentation checks passed; no live inspection, packet trace, changes, commit or push. Earlier entries retain superseded proposal history.

### Section 6 executable HTTP-bootstrap candidate — Ready for review

Prepared a proxy-only Compose manifest, explicit maintenance/ACME Nginx config, two narrow runtime/saved-rule firewall helpers and an exact human execution/verification/rollback runbook. Pinned the official Nginx ARM64 manifest using public registry metadata. OCI/host TCP 80/443 allowances, Docker port-80 publishing and actual HTTP listening are distinguished; no 443 publishing or HTTPS readiness is claimed. DNS and addressing evidence were not reassessed. Certbot and application services remain excluded.

Verification: local Compose parsing, shell syntax, saved-rule transformation/rollback tests and documentation checks. No live host/OCI changes or image/container execution; target Nginx config/runtime validation and recovery/firewall preflight remain explicit pre-exposure gates. No commit or push. Section 6 remains open; repository artifacts are review candidates, not evidence of deployment.

### Section 6 hostname SSH identity evidence — Ready for review

Recorded human successful existing-key SSH to sokoladas.eu (79.76.117.246), the exact ED25519 host fingerprint in docs/server.md, and OpenSSH recognition of that key for both the former ephemeral and current reserved addresses. This supplements DNS with verified SSH reachability/server identity; no HTTP/HTTPS or application readiness is inferred. Updated the Section 6 evidence without changing TODO completion or bootstrap approval scope. Documentation fingerprint transcription, local links and whitespace checked; no live access/changes, commit or push.

### Section 6 DNS evidence and next HTTP-bootstrap approval package — Ready for review

Recorded human Namecheap apex A/www CNAME changes and removal of parking CNAME/URL redirect. Mac A/AAAA evidence resolves both names to 79.76.117.246 with no IPv6 address; the accidental AAA query is excluded. Marked the DNS prerequisite complete and removed its completed TODOs without claiming worldwide propagation or independent testing.

Prepared only the next live approval package: exact stateful OCI TCP 80/443 additions, tagged host INPUT equivalents and netfilter-persistent storage, minimal Nginx edge/port-80 model, ACME token routing, server/external checks and scoped rollback. The latest human instruction explicitly replaces pre-HTTPS redirects with maintenance 503; accepted redirects return at HTTPS activation. TCP 443 is policy-only now; Certbot issuance, TLS publishing and renewal remain separate. No UFW, firewall-model replacement or application changes.

Verification: documentation consistency, local links/whitespace, human DNS-output interpretation and retained historical/accepted architecture evidence reviewed. Nginx snippet is proposed review text, not a deployed or runtime-tested file. No live access/changes, commit or push; Section 6 remains open.

### Section 6 reserved public IPv4 evidence — Ready for review

Recorded Marijus's completed stable-address change: reserved resource sokoladas-public-ip / 79.76.117.246 replaces ephemeral 152.70.25.153, assigned to unchanged primary private IPv4 10.0.0.52. Existing-key marijus SSH succeeded with the same ED25519 server identity. OCI displays the public address as Reserved while the same row says IP lifetime: Ephemeral; retained both observations without reclassifying the reserved address or inventing a cause.

Updated inventory, Section 6 plan, README and remaining TODO work; completed allocation/cutover is not reopened. Human reports no DNS, firewall, Nginx, Docker or application changes. Pricing and broader verification are not inferred. Checked documentation consistency, links, whitespace and preservation of historical evidence/accepted architecture. No independent live access or additional live changes, commit or push; Section 6 remains open.

### Section 6 domain, stable addressing and HTTPS plan — Ready for review

Added an ordered assessment/implementation plan for an OCI reserved IPv4 on the existing VM, apex A/www CNAME records, exact web ingress semantics, proxy-only bootstrap/maintenance HTTPS, isolated staging-CA tests, trusted issuance, accepted container renewal/hourly reload checks and rollback. Explicit approval groups preserve SSH/Serial Console recovery, InstanceServices and Docker-owned firewall rules. Released ephemeral IPv4 is not a rollback destination; current price/quota and DNS evidence remain live-execution gates. sokoladas.online is reserved and untouched; application deployment is deferred.

Verification: reviewed accepted Section 5 consistency, vendor documentation, sequencing, command placeholders, source/local links and whitespace. No live OCI/Namecheap/DNS/server assessment or mutations; no Compose/scripts or application artifacts created, no commit or push. Server inventory and accepted architecture are unchanged; Section 6 TODOs remain unfinished. Account-specific costs, recovery availability and runtime behavior are not newly verified.

### Section 5 application architecture accepted and closed — Human accepted

Marijus explicitly accepted the Section 5 architecture, including the final edge/app/db capability policy, canonical apex/www redirects, containerized Certbot renewal and hourly Nginx certificate checks. Recorded acceptance throughout the current design/README and removed completed Section 5 design TODOs. No unresolved architectural decision remains in Section 5; executable image contracts, PostgreSQL compatibility, registry selection, secret provisioning/custody, state-retention decisions and runtime verification remain explicit prerequisites in Sections 6–8. Closure does not authorize data loss or claim implementation readiness without these checks.

Verification: reviewed the complete documentation diff, local links, whitespace, absence of secret material, unchanged server inventory and retention of unfinished implementation work. No Compose, scripts or live changes. Human authorized committing the accepted documentation without pushing. Earlier entries below preserve the review history and superseded proposals; this acceptance applies to the final architecture only.

### Section 5 network, canonical hostname and containerized TLS revision — Ready for review

Recorded the human-directed edge/app/db policy: API has no initial outbound Internet capability; a separate egress network is deferred until an actual approved integration needs it. Recorded sokoladas.eu as canonical, permanent www-to-apex and HTTP-to-HTTPS redirects with the ACME challenge exception. Updated the in-principle approved containerized Nginx/Certbot model, replacing the earlier host timer with a renewal loop and proposing hourly certificate-content checks plus a narrowly scoped, independently testable validation/reload operation. Shared certificate/challenge storage remains unchanged. Other architecture contracts retain their status; Section 5 is not accepted or closed.

Verification: reviewed service/network memberships, TLS lifecycle, redirect/bootstrap consistency, remaining decisions, local links and whitespace. No Compose, scripts or live changes; docs/server.md unchanged. No runtime verification, commit or push. Earlier entries preserve the superseded proposals as history.

### Section 5 Nginx decision and revised TLS proposal — Ready for review

Recorded the human-approved Nginx choice: administrator familiarity, explicit conventional configuration and transparency are primary; resource efficiency is secondary. Revised the proposal with a short-lived Certbot webroot job, root-owned renewal timer/reload sequence, bootstrap and redirect behavior, explicit apex/www handling, shared certificate/challenge volumes, Nginx worker-readable access secret, DNS resolution and health checks. Nginx is accepted; this TLS workflow and remaining architecture are still proposals. Replaced the resolved proxy-selection TODO with unfinished TLS workflow work; Section 5 remains open.

Verification: reviewed documentation consistency, local links, whitespace and scope against the accepted inventory; consulted primary Certbot/Nginx documentation. No Compose or runtime configuration created, no live systems accessed, no commit or push; no runtime or exact Certbot ARM64-image verification claimed. Earlier proposal entry below records the initial proposal before this decision.

### Section 5 architecture proposal — Ready for review

Added a clearly proposed demo architecture and linked it from README/TODO: four long-running services in one Compose project, Caddy versus Nginx comparison, explicit application/database/egress networks, persistent DB/TLS state, conditional uploads, restricted per-service file secrets, health/migration/restart contracts and prebuilt ARM64 image delivery. The proposed server layout keeps secrets outside release/configuration files and application source outside this repository. Staging access, data, payment and email defaults and the genuine approval/application-contract blockers are explicit; no target decision is recorded as accepted.

Verification: compared the proposal with the accepted Section 4 baseline and public primary documentation, including current Nginx ACME support, PostgreSQL 18 volume layout, Next.js build/runtime environment behavior and Compose file-secret permission limits. Reviewed service/network/secret/volume consistency, links, whitespace and preservation of all existing TODO tasks and server inventory. No Compose/Dockerfile/Caddyfile implementation, application code, live server/OCI/DNS access, application-repository access, commit or push. No deployment/runtime verification is claimed. Section 5 remains open; this design is Ready for review, not Human accepted.

### Docker host installed and verified — Human accepted

Implemented the owner-approved rootful Docker target on sokoladas-demo. September 8 preflight at 10:01:35 UTC reconfirmed Resolute/ARM64, no conflicting packages, space and SSH access. Added the official scoped Docker key/deb822 source, authenticated APT metadata and reviewed the simulation. Installed exactly five packages at 10:02:39–10:02:56 UTC: docker-ce/docker-ce-cli 29.8.0, containerd.io 2.3.4, Buildx 0.37.0 and Compose 5.5.1, all arm64. No package removals/upgrades or optional runtime/management packages. Created daemon.json before auto-start: default Docker data-root, local logs, 10m × 3 files, compression. Retained default containerd storage and both LXD packages unchanged.

Verified through 10:04:34 UTC: Docker/containerd enabled and active, CLI/server ARM64, intended roots, effective local log options inherited by an official ARM64 hello-world container, empty docker group and denied marijus access without sudo, fresh SSH, unchanged public listener inventory and no failed units. Removed the test container/image; zero containers, images, volumes and build cache remain. Updated current README/inventory and removed completed Section 4 TODO items; actual deployment forwarding/published-port verification remains unfinished. Approved restart guidance is documented; no application deployed.

Docker's automatic startup enabled IPv4 forwarding, changed its FORWARD default to DROP and added bridge/NAT/forwarding chains. Host INPUT/InstanceServices and original FORWARD REJECT were preserved; saved IPv4/IPv6 rules and SSH hardening hashes match preflight. No manual firewall policy, OCI, DNS, SSH or Section 6 web-exposure changes. The default containerd config dump emitted a legacy-version migration warning but succeeded; no rewrite was needed and service journals had no warning-or-higher entries in the inspected interval. A local retained SSH shell lacked writable stdin; fresh post-install sessions verified access instead.

Verification includes package transaction/origins, daemon JSON validation, runtime/architecture/log configuration assertions, cleanup, LXD package verification, network comparisons, documentation diff, shell/JSON syntax and relative links/whitespace. No reboot/reload, bridge egress/published-port, rotation stress or rollback test is claimed. Historical observations remain preserved. No commit or push occurred during implementation.

Acceptance recorded 2026-09-08: Marijus explicitly accepted the Section 4 Docker host implementation and documentation, superseding the earlier assessment/proposal review status. Docker-managed runtime bridge/NAT changes and required future published-port verification remain unchanged. Final repository checks cover the accepted diff, local links, shell/JSON syntax, whitespace and preservation of remaining TODO work. No additional live changes; the owner authorized committing the accepted changes without pushing.

### Section 4 Docker assessment and implementation proposal — Ready for review

Performed authorized read-only SSH inspection of sokoladas-demo on September 8, 09:34:12–09:36:49 UTC. marijus sudo required authentication; the owner explicitly approved ubuntu read-only sudo, which succeeded. Recorded runtime/package/service/socket state, APT sources/keyring inventory, storage and standard data-root paths, users/rootless prerequisites, journald and Docker-relevant forwarding state. No Docker/containerd/runc/Podman installation found; LXD installer packages and its active activation socket are present, not a running LXD runtime. No evidence proves Docker data-root was never created historically.

Verified official Docker support for Resolute/arm64 against documentation and the public package index. Proposed exact package versions, sudo-based rootful administration without group grants, default Docker/containerd storage locations, bounded local logs, restart guidance, installation/ARM64 checks and withdrawal considerations. Compared rootless and docker-group alternatives; all target choices and live commands remain proposals. Updated README and replaced the completed initial inventory TODO with review/approval and fresh-preflight work; Section 4 remains open.

Verification: cross-checked live views, package dependencies and public compatibility evidence; reviewed documentation diff, proposed shell/JSON syntax, relative links and whitespace. No APT refresh, runtime invocation, software/service/configuration/network/group changes, secret collection, commit or push. Normal SSH/sudo audit effects remain. No installation, rootless execution, container networking, reboot persistence, rotation stress test or rollback result is claimed. Assessment and plan are Ready for review, not Human accepted.

### Section 3 closed on final human OCI evidence — Human accepted

Recorded Marijus's confirmation that public-subnet has exactly one attached Security List, Default Security List for demo-vnc, with Console pagination `1 - 1 of 1 total items`, and that the earlier ingress evidence showed Stateless: No for the recorded rules. This resolves the final attachment/statefulness task without independent OCI inspection.

Reviewed the existing host, OCI, rpcbind, external TCP, and UDP 123 evidence; no other unresolved requirement belongs to the present Section 3 baseline. Removed its completed TODO section without renumbering sections 4–10. Updated the inventory/current limitations and README completion status, and reconciled README's stale rpcbind proposal with the previously recorded human execution. Historical assessments and change-log entries are preserved; the latest inventory record supersedes their open-task statements.

Verification: compared documentation with the supplied evidence, reviewed the scoped diff, checked relative links and whitespace, and confirmed preservation of later TODO sections and historical entries. Remaining Docker/web enforcement belongs to sections 4/6. Existing gateway-flag, broader-reachability, and saved-rule/persistence limits remain explicit; no new live or universal exposure verification is claimed. No live access or changes, commit, or push occurred during the documentation reconciliation.

Acceptance recorded 2026-09-08: Marijus explicitly accepted the Section 3 network/firewall baseline and documentation, including the supporting September 7 Section 3 entries below. This supersedes their historical Ready for review statuses; technical conclusions, evidence limits, and completed TODO removal are unchanged. Final repository checks cover the full accepted diff, whitespace, local documentation links, secret/generated-file review, and preservation of the remaining roadmap. The owner authorized committing all accepted Section 3 changes; no push is authorized.

## 2026-09-07

### Human UDP 123 live-rule reconciliation recorded — Ready for review

Marijus reports consecutive read-only nft, iptables-save, and iptables -S checks on sokoladas-demo, all showing UDP 123 restricted to destination 169.254.169.254. Recorded semantic consistency of the address and /32 representations, removed the resolved TODO item, and updated README/current inventory wording. Earlier conflicting observations remain historical evidence; no cause is invented.

The supplied commands inspect live rules, so no fresh saved-file comparison or reboot-persistence result is claimed. This boundary does not retain the resolved live-rule discrepancy as a blocker. Section 3 remains open only for complete subnet Security List attachments and ingress statefulness evidence.

Verification: compared documentation with the human report, reviewed the scoped diff, checked relative links/whitespace and preservation of prior evidence. No independent live verification, live changes, commit, or push. Ready for review, not Human accepted.

### Human external TCP and OCI egress evidence recorded — Ready for review

Recorded Marijus's September 7 Mac tests against 152.70.25.153: TCP 22 connected; TCP 111, 80, and 443 timed out. These establish source-specific outcomes, not the filtering layer, UDP results, or universal reachability. Recorded one Default Security List for demo-vnc egress rule: 0.0.0.0/0, all protocols/ports, Stateless No (unrestricted stateful IPv4 permission at that list).

Reviewed UDP 123 against original evidence: single-address nft and /32 iptables destination syntax are equivalent. The genuine earlier conflict was nft's destination match versus no destination match in the human iptables-save output and agent-read saved file. Recorded both exact observations and retained only that unresolved evidence issue; both permit OCI NTP, so no policy change is justified.

Removed completed external TCP/egress tasks, narrowed Section 3 to complete subnet Security List attachments/ingress statefulness and UDP 123 reconciliation, and moved future container/web enforcement to sections 4/6. No further live configuration requirement was identified for the current baseline; Section 3 remains open for evidence reconciliation. Gateway flag and untested UDP/other sources remain limitations, not invented additional change requirements.

Verification: compared human evidence and original rule text, reviewed scoped documentation/TODO changes, checked links/whitespace, and preserved prior history. No live access or changes, independent OCI verification, commit, or push. Ready for review, not Human accepted.

### Human-executed rpcbind retirement recorded — Ready for review

Marijus reports successful execution of the approved `systemctl disable --now rpcbind.socket rpcbind.service` followed by `systemctl mask rpcbind.socket rpcbind.service`, both with sudo, on sokoladas-demo. Both units are masked and inactive (dead); the privileged port-111 socket check returned no output and `sudo rpcinfo -p` returned connection refused. Packages were retained. Exact execution/verification times were not supplied.

Recorded commands, human evidence, expected local portmapper failure, and verification limits in docs/server.md; removed the completed rpcbind TODO item. Earlier observations and rollback guidance remain preserved. Section 3 remains open for remaining OCI/network verification and later web/container enforcement; the UDP 123 discrepancy is unchanged.

Verification: compared documentation with the human report, reviewed the scoped edits, checked relative links/whitespace and preservation of remaining TODO items/history. No independent live verification, post-reboot result, broader service-health result, or fresh firewall comparison is claimed. No agent live access or changes, commit, or push. Documentation is Ready for review, not Human accepted.

### rpcbind dependency preflight — Ready for review

Read-only SSH inspection of sokoladas-demo on September 7 starting 17:40:18 UTC. Both rpcbind units remain enabled/running. Installed relationship scan found only nfs-common Depends on rpcbind and no installed recommendation. Cross-checked live and installed unit dependencies, mount/automount configuration, RPC registration, NFS configuration/statd state, and guest-tooling metadata. Found the dormant rpc-statd requirement on rpcbind.socket omitted from loaded-only reverse-dependency output; no active NFS data mount or other registered RPC service was found.

Conclusion: safe to disable/mask both units for the observed role while retaining packages, with separate human approval and execution still required. Recorded operational loss, exact unexecuted rollback/verification steps, and limits in docs/server.md; narrowed the existing TODO to disposition and authorized implementation. Section 3 remains open; no package-removal clearance or successful stopped-service test is claimed.

Verification: checked service state against sockets, package relations against APT, mount/unit/configuration and statd peer evidence, reviewed diff/relative links/whitespace. Noninteractive sudo required authentication; protected per-user jobs, other mount namespaces, and private/compiled agent internals were not exhaustively audited. The readable evidence supports the scoped service-only conclusion, not an absolute absence-of-consumers guarantee. No live service/package/configuration changes, OCI access, secret capture, commit, or push. Ready for review, not Human accepted.

### OCI network evidence and firewall direction recorded — Ready for review

Incorporated Marijus's September 7 Console observations: primary VNIC/subnet, ephemeral public IPv4, default Internet Gateway route, no NSGs or subnet IPv6 prefixes, and the three reported default Security List ingress rules. Combined these with prior guest and human privileged evidence without claiming independent OCI verification or new external reachability.

Recorded the owner's direction in README and the inventory: retain iptables-nft/netfilter-persistent, preserve InstanceServices, keep SSH available without fixed source restrictions, defer global IPv6 and web ingress, and keep RPC/internal service ports nonpublic. Proposed reversible rpcbind service/socket retirement after dependency preflight and separate approval, with package removal deferred. Recorded exact proposed commands, rollback, and verification scope; executed none.

Retained the UDP 123 discrepancy: both reported forms allow the OCI NTP endpoint, so it does not block retaining policy; reconcile before modifying/saving/restoring the affected rules. Narrowed Section 3 to unfinished evidence, rpcbind disposition/authorized implementation, external verification, and later web/container enforcement. Section 3 remains open. Complete Security List attachments, egress/statefulness, and broader reachability are not supplied.

Verification: compared documentation with the human report and prior guest evidence, consulted public primary technical documentation, reviewed the diff, and checked relative links/whitespace. Earlier history preserved. No new SSH inspection, independent OCI access, live changes, credentials, commit, or push. Ready for review, not Human accepted.

### Network and firewall assessment — Ready for review

Authorized read-only SSH inspection of sokoladas-demo on September 7, 17:11:55–17:13:07 UTC. Recorded guest interfaces, IPv4/IPv6 routes and enablement, complete returned TCP/UDP listener inventory, RPC package/service dependencies, firewall technology/persistence, and readable saved IPv4/IPv6 rules in docs/server.md. Updated Section 3 context and remaining verification/decision work; Section 3 remains open.

Observed wildcard SSH and rpcbind, loopback DNS/chrony sockets, and interface-bound DHCP. nfs-common depends on rpcbind, but no mounted NFS filesystem or other registered RPC program was identified. Image-supplied NFS support is a hypothesis, not established installation history. Saved OCI IPv4 rules reject input beyond SSH/ICMP/loopback/established traffic; saved IPv6 has ACCEPT policies only. No policy or rpcbind-retirement decision adopted.

Verification: cross-checked sockets with systemd units, network addresses/routes with networkctl and kernel values, package dependencies with local metadata, and persistence with readable rule files/plugins. Reviewed documentation diff, links, and whitespace. Agent sudo required interactive authentication; Marijus subsequently supplied privileged socket and loaded-rule output (save timestamps 17:14:33/49 UTC), confirming socket ownership, IPv4 input rejection, and empty IPv6 ACCEPT chains. Recorded a discrepancy: nft scopes UDP 123 to 169.254.169.254, while iptables-save and the saved file do not constrain the destination within the link-local chain. Exact agreement for that exception remains unverified. OCI configuration, public reachability beyond this SSH source/session, and other network namespaces remain unverified. Assessment documentation is Ready for review with these limits, not Human accepted or completed exposure verification. No live administrative changes, OCI/DNS changes, secret capture, commit, or push.

### OCI Serial Console recovery verified by owner — Ready for review

Marijus reports successful end-to-end recovery-access verification on 2026-09-07: created a local OCI console connection using a dedicated RSA key, reached the serial console, and logged in interactively as marijus using the local Linux password. This establishes access independent of normal SSH; no password SSH policy change is implied.

Recorded the human evidence and recovery sequence in docs/server.md, updated README's recovery status, and removed the final recovery-access item and now-complete TODO section 2 without renumbering later sections. Earlier assessment limitations and historical change-log entries remain preserved.

Verification: checked documentation against the supplied report, reviewed the diff, checked relative links/whitespace, and verified preservation of later TODO sections and prior history. No independent agent live verification or server/OCI changes, commit, or push. No credentials recorded. Exact connection commands/identifier and credential custody were not supplied; successful access does not establish repair of every boot/OS failure. Documentation is Ready for review, not Human accepted.

### Human-performed SSH hardening recorded — Human accepted

Recorded the owner's creation of `/etc/ssh/sshd_config.d/90-sokoladas-hardening.conf`: `PermitRootLogin no`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PubkeyAuthentication yes`, `X11Forwarding no`, and `AllowTcpForwarding yes`. Owner reports successful `sshd -t` (exit 0), confirmation of intended effective values with `sshd -T`, then SSH service reload. Exact execution times were not supplied.

Human verification: ubuntu key login and passwordless sudo worked before hardening. Root/opc key logins executed cloud-image redirects to ubuntu without shells; their authorized_keys entries were reported to contain forced commands and disabled port/agent/X11 forwarding. After reload, fresh marijus and ubuntu key sessions succeeded, ubuntu retained passwordless sudo, and direct root SSH was rejected.

Decisions: marijus primary administrator; ubuntu retained as tested recovery administrator; opc retained without cleanup. SSH remains on port 22; TCP forwarding intentionally remains enabled for administrative tunneling. Recorded exact configuration and evidence in docs/server.md and decisions in README.md.

Closed the supported TODO section 2 items. Retained its existing OCI console/recovery task: an alternate tested SSH administrator does not establish access when SSH/networking fails. The owner subsequently verified `sudo -l -U marijus` returned `(ALL : ALL) ALL`. Additional context-specific/negative authentication or forwarding tests were not supplied and are not claimed. Historical assessment results remain intact.

Verification: compared documentation with the human report, reviewed the task diff, checked relative links/whitespace and preservation of older history and later TODO sections. No additional live inspection, live changes, OCI/DNS access, commit, or push. This SSH hardening documentation update is Human accepted.

### SSH and access hardening assessment — Ready for review

Read-only SSH inspection on September 7, 14:12:21–14:13:08 UTC (remote clock). Verified marijus login using only publickey; server advertised only publickey for that session. Readable `60-cloudimg-settings.conf` sets `PasswordAuthentication no`; main file disables keyboard-interactive and enables PAM. Root/public-key default comments were not treated as effective configuration. SSH service/socket are active with wildcard IPv4/IPv6 port 22 listeners.

Recorded account/group and readable key metadata, local marijus password-set status, and cloud provisioning intent for ubuntu and opc. The opc cloud-image fragment sets `ssh_redirect_user: true`; actual protected key/redirect behavior remains unverified. Ubuntu fallback and cloud-intended passwordless sudo remain untested. No password-based SSH access was demonstrated or attempted.

Unprivileged `sshd -T` failed on unavailable host keys, `sudo -n -l` required interactive authentication, and unprivileged firewall queries/other-account key traversal were denied. No privilege bypass attempted. Exact read-only human checks and scope limits are recorded in docs/server.md. No effective-policy, firewall, or fallback success is claimed from failed checks.

Updated TODO section 2 context and changed the unconditional password-disable task into a decision after effective-policy verification, since current readable configuration already disables it. Section 2 remains open; no hardening implemented or new hardening decision adopted.

Verification: reviewed the task diff and evidence attribution, relative links, whitespace, and preservation of prior history/later roadmap sections. Only docs/server.md, TODO.md, and CHANGELOG.md updated. No live configuration, user/key/sudo/firewall/service/package changes, OCI/DNS access, commit, or push. Normal read-session audit/access-time effects were not suppressed. Human review is pending.

### Human-performed base server setup recorded — Human accepted

Recorded the owner's manual changes: generated `en_US.UTF-8` and `lt_LT.UTF-8`, set system `LANG=en_US.UTF-8` and timezone `Europe/Vilnius`, created/enabled a 2 GiB `/swapfile`, added `/swapfile none swap sw 0 0` to `/etc/fstab`, set `vm.swappiness=10` and persisted it in `/etc/sysctl.d/99-swappiness.conf`, then rebooted. Exact execution/reboot times were not supplied.

Human post-reboot verification: `timedatectl` reports the chosen timezone, synchronized clock and active NTP; `swapon --show` and `free -h` report 2 GiB swap; fstab contains the swapfile entry; `/etc/default/locale` and `localectl status` report `LANG=en_US.UTF-8`; `locale -a` includes both generated locales.

Decision: retain interactive-login `LANG=C.UTF-8` / `LC_CTYPE=C.UTF-8`. The owner traced this to Ubuntu `base-files`-owned `/etc/profile.d/01-locale-fix.sh` executing `locale-check C.UTF-8` and deliberately chose not to modify it. No additional host packages are required now; future installation remains requirement-driven. The earlier observed hostname `sokoladas-demo` needs no change for this task.

Removed completed TODO section 1 without renumbering later sections. Added the configuration/evidence record to docs/server.md and replaced README's open swap question with the owner's selected direction. Historical no-swap observations and earlier change-log entries remain intact.

Verification and limitations: checked documentation against the supplied report, reviewed the task diff, relative links and whitespace, and confirmed later TODO sections/history were preserved. No independent live inspection or changes were performed. Final human verification: post-reboot `sysctl vm.swappiness` returned `vm.swappiness = 10`. Exact swapfile creation commands/permissions and tested bootstrap automation were not supplied and are not claimed. The original section's swap-strategy decision is resolved; these evidence limits do not create an additional package-installation or locale-fix task. Base server setup and its documentation are Human accepted. No commit or push.

### Human-observed OCI cost verification recorded — Human accepted

Recorded Marijus's September 7 OCI Console observations in docs/server.md: `sokoladas-demo` uses `VM.Standard.A1.Flex` with 2 OCPUs and 12 GB RAM; the displayed Always Free A1 allowance is 3,000 OCPU-hours and 18,000 GB-hours/month (described as 4 OCPUs and 24 GB RAM). One 47 GB boot volume is marked Always Free, with no additional block volumes in the inspected compartment/region view. Cost Analysis for September 1–7 shows €0.00 Cost To Date and €0.00 each for Compute, Block Storage, and Virtual Cloud Network.

Removed the remaining TODO 0 cost-verification item and its now-empty section without renumbering later sections. Updated README's cost-evidence wording; an explicit spending limit and recurring check cadence remain open rather than being inferred from the zero-cost observation.

Verification: compared the documentation against the supplied human observations, reviewed the task diff, checked relative links and whitespace, and verified preservation of prior change-log entries and later TODO sections.

Limitations: human-reported, point-in-time control-plane evidence; no independent Console access, screenshots, or exports. The volume result is limited to the inspected compartment/region view; future zero cost is not guaranteed. Preserved historical/guest storage values separately without assuming an exact unit conversion. No live server access, OCI access or changes, commit, or push. This documentation update is Human accepted; earlier accepted work retains its status.

### Scoped live baseline inspection — Human accepted

Performed the authorized read-only SSH inventory/workload discovery for TODO section 0 against `marijus@152.70.25.153`, reporting hostname `sokoladas-demo`, on 2026-09-07 at 12:30:42–12:31:36 UTC (remote clock). Cost/Free Tier verification and TODO sections 1 onward were excluded.

Observed and documented in docs/server.md:

- Ubuntu 26.04.1 LTS, ARM64, Oracle kernel `7.0.0-1010-oracle`, two visible CPUs, about 11 GiB usable RAM, no active swap, one 46.6 GiB disk, and approximately 42 GiB free on root.
- Working SSH at the authorized public address, guest private address `10.0.0.52/26`, and default route via `10.0.0.1`; cloud configuration and address allocation type were not independently verified.
- OS/cloud-agent workloads, zero failed systemd units, and no recognizable application stack in the inspected views. TCP/UDP 111 wildcard listeners were observed alongside SSH; public reachability remains unknown.
- No common application/runtime packages, PATH executables, Docker socket, or common application data directories identified; OS/account state and package metadata backups exist. This is not proof of an empty/disposable server.

Repository changes: added dated live evidence and limitations while preserving historical reports; removed the completed inventory-recording item from TODO section 0 and narrowed the workload/data item to owner confirmation and unresolved paths. The cost item and all later sections remain unchanged.

Verification: cross-checked guest identity/resources, disk/mount views, running services/process names, sockets, installed package names, command availability, and selected directory metadata. Reviewed the repository diff, relative links, whitespace, preservation of prior history, and restriction to the three authorized documents.

Limitations: local sandbox initially blocked SSH, then the authorized retry succeeded. Protected-directory/size checks with `sudo -n` failed because interactive authentication was required; no password or configuration changes were attempted. At inspection time, valuable-data assessment required owner input; the subsequent confirmation below resolves the preservation requirement while protected paths remain uninspected. No OCI/DNS/cost inspection, external port scan, firewall/SSH policy audit, or backup/restore test occurred. No secret contents were collected. Read-oriented sessions may cause normal system audit/access-time effects; these were not suppressed or audited. No administrative mutations, commit, or push. Human review is complete and the scoped inspection is Human accepted.

Owner confirmation recorded 2026-09-07: this is a freshly provisioned demo VM with no pre-existing application or user data requiring preservation. Protected paths may contain normal OS/cloud-provider state but were not inspected; no valuable pre-existing application data is expected there. OS configuration and repository-documented infrastructure work may be treated as reproducible until persistent application data is introduced. This is owner confirmation, not additional inspection evidence or authorization for live/destructive changes.

Acceptance update: recorded the confirmation in docs/server.md and removed the resolved owner/data-confirmation item from TODO section 0. Cost verification remains open; later TODO sections and prior observations are unchanged. No additional server inspection or live changes, commit, or push.

### Documentation remediation — Human accepted

The human approved the remediation plan; this implementation is Human accepted.

Changed:

- Clarified repository versus live authorization, explicit approval for destructive/access-breaking actions, decision boundaries, intentional policy overrides, and read-only task behavior.
- Defined Implemented, Verified, Ready for review, and Human accepted; documentation and proposed roadmap/history updates are included before review.
- Assigned existing files distinct responsibilities; consolidated historical server inventory and evidence limitations in docs/server.md without external inspection.
- Reconciled account/status wording, removed existing baseline file-creation tasks from TODO, and ordered DNS/access tasks after their prerequisites.
- Added minimal secret/key/generated-file ignore patterns and handling rules; exposed Docker administration privileges and recovery prerequisites as decisions/checks.
- Kept operational secrets, staging boundaries, costs, backup needs, and actual access/network verification open; deferred unnecessary tooling and separate policy documents.

Verification:

- Reviewed the complete resulting six-file change, including previously untracked documents; checked whitespace, relative documentation links, and internal consistency.
- Checked ignore behavior using synthetic paths with Git: environment files, private-key patterns, and macOS metadata are excluded; sanitized `.env.example`, public keys, certificates, YAML configuration, and documentation remain eligible for tracking.
- No secrets or private material were introduced in the reviewed text. Ignore rules do not protect already tracked files and are not a secret scanner.

Limitations:

- Repository-only work: no server, OCI, DNS, or other external inspection or changes. No SSH/firewall/Docker/recovery improvements or fresh live verification are claimed.
- Historical observations retain their original uncertainty; the public address is not established as current. Operational follow-up remains in TODO.
- No commit or push; human review is complete and the remediation is Human accepted.

## 2026-09-06

### Base server preparation

Completed:

- Updated Ubuntu package indexes
- Upgraded installed packages
- Created `marijus` administrator account
- Added `marijus` to `sudo`
- Installed SSH public key
- Verified SSH login using key authentication
- Verified sudo access

Verification:

```bash
whoami
sudo whoami
```

Notes:

- Default ubuntu account retained as fallback administrator.
- Password SSH authentication has not yet been disabled.

Evidence qualification added 2026-09-07: the completion and key-login statements above are preserved historical reports. No captured command outputs were included. `whoami` and `sudo whoami` address user identity and sudo behavior, not SSH authentication method or effective password-authentication policy. Successful key login would not by itself establish key-only access. The password-authentication note describes the recorded September 6 state, not a fresh observation.
