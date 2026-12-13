# Disaster recovery — complete loss of `sokoladas-demo`

**Status:** Ready for review (GIN-009, 2026-12-13; refreshed by GIN-007). The
backup sets, isolated restores and owner-held independent copies are verified. A
normal reboot of the current host recovered automatically on 2026-12-13; a full
rebuild on a brand-new VM has **not** been exercised end-to-end. Treat the
untested steps below as a reviewed procedure, not as proven automation.

This runbook covers both hosted applications and the private `ginAdmin`
administration workspace. It is written to be usable **without the current VM**.

## What survives, and where

| Material | Remote location (encrypted rclone `crypt`) | Contents |
|---|---|---|
| Sokoladas | `sokoladas-backups/sets/<UTC timestamp>/` | PostgreSQL dump, media volume, host config/secrets, applied release manifest |
| SapiensMetric | `sapiensmetric-backups/sets/<UTC timestamp>/` | MySQL dump, host config/secrets, image pins, `SOURCE_COMMIT` |
| ginAdmin workspace | `ginadmin-backups/sets/<UTC timestamp>/` | Workspace archive including `.git` history, tasks, docs, harness/scripts |
| Infrastructure source | public `github.com/marijustechin/sm-oracle-infra` | This runbook, scripts, Compose, proxy and restore tooling |
| Application images | public GHCR by immutable digest | `smshop-web`, `smshop-api`, `sapiensmetric-api`; `mysql`, `postgres`, `nginx`, `certbot` |
| TLS certificates | reissued by Let's Encrypt | No certificate backup is required |

All three backup prefixes live on the owner-approved Google Drive account
(verified 2026-12-13; the account address is recorded only in the private
administration workspace). They are encrypted client-side by rclone `crypt`;
Google stores no plaintext names or content.

Retention is 7 daily + 4 weekly sets for each application and 14 daily + 8
weekly sets for the workspace. A set is usable only when it carries `COMPLETE`
and its `sha256sums.txt` verifies.

## Materials the owner must hold independently

These are **not** recoverable from the VM, by design:

1. **Google account** — the owner-approved Drive account; password, second
   factor and recovery options (the account address is held in the private
   administration workspace).
2. **rclone crypt password and salt** — the plaintext values from the recovery
   bundle (`crypt-recovery.txt`), plus the `[crypt]` remote configuration
   (`rclone.conf`). **Without these, every backup set is unreadable.** The live
   VM stores only the obscured values in
   `/etc/sokoladas-staging/backup/rclone.conf`; the plaintext recovery copy is
   deliberately not on the server. The owner confirmed possession and an
   offline decryption on 2026-12-13 (LOCAL-002).
3. **OCI Console access** — tenancy/compartment, permission to create a
   `VM.Standard.A1.Flex` instance in the Frankfurt region, and access to the
   reserved public IPv4 `sokoladas-public-ip` (`79.76.117.246`).
4. **Namecheap DNS access** — only needed if the reserved IP cannot be reused.
5. **A new SSH key pair** for the replacement VM (a fresh key is fine).
6. **This runbook** — the public repository can be cloned without credentials.

Regenerable or not required for recovery:

- rclone OAuth token — re-run `rclone authorize drive` with the Google account.
- GitHub SSH deploy key — only needed for later repository pushes; regenerate
  and add it to the repository settings.
- GHCR credentials — the application images are publicly pullable by digest.
- Application secrets (JWT, database, SMTP, Google client secret) — inside the
  encrypted `config.tar.gz` of each application set.
- `sapiensmetric_backup` MySQL account password — inside the SapiensMetric
  config archive (`etc/secrets/sm_backup_password`).

> **Deletion risk:** the live rclone token has full Drive scope and the folder
> capability `canDelete`. A process with root access on the VM can purge all
> remote sets. Keep an independent encrypted copy outside this Google account
> (for example a periodic `rclone copy gdrive: /offline/encrypted-drive` from the
> owner's machine; copy `gdrive:`, not `crypt:`, so the local copy stays
> encrypted, or use a Google Takeout export) so that a compromised or lost VM
> cannot destroy every backup.

## 1. Provision the replacement host

OCI resource creation is still manual; the rebuild boundary is not automated.

- Region Frankfurt; shape `VM.Standard.A1.Flex`, 2 OCPU / 12 GB; Ubuntu 26.04
  LTS ARM64 (`aarch64`); boot volume ~50 GB; VCN `demo-vnc`.
- OCI security list: allow TCP 22, 80 and 443 only.
- Reattach the reserved public IPv4 `79.76.117.246` to the new instance. If it
  cannot be reattached, update the Namecheap `A` records for `sokoladas.eu`,
  `www.sokoladas.eu` and `api.sapiensmetric.eu`.
- Install the host baseline: Docker Engine + Compose plugin, `git`, `rclone`,
  `python3`, `curl`, `openssl`, `jq`, `tar`, `gzip`. Do not install application
  runtimes or databases on the host.
- Keep key-only SSH and an independent recovery path (OCI Serial Console or the
  `ubuntu` account) available before changing access.

## 2. Restore backup access

Copy the owner-held `rclone.conf` (with the `[gdrive]` token and `[crypt]`
password/salt) to the new host:

```sh
sudo install -d -o root -g root -m 0700 /etc/sokoladas-staging/backup
sudo install -o root -g root -m 0600 rclone.conf /etc/sokoladas-staging/backup/rclone.conf
sudo rclone --config /etc/sokoladas-staging/backup/rclone.conf lsd crypt:
```

Expected top-level prefixes: `sokoladas-backups/`, `sapiensmetric-backups/`,
`ginadmin-backups/`. If the token has expired, re-authorize Google Drive with
the account above and install the new token with
`sudo /usr/local/sbin/sokoladas-backup set-token` (after step 3 installs the
tooling).

## 3. Recover the infrastructure repository and workspace

```sh
git clone https://github.com/marijustechin/sm-oracle-infra.git
cd sm-oracle-infra
```

The Sokoladas backup records the exact infrastructure commit in
`template-VERSION`; check it out before installing the template. The workspace
backup is independent of this repository and can be recovered first if the
task records are wanted immediately:

```sh
SET=$(rclone --config /etc/sokoladas-staging/backup/rclone.conf \
  lsf --dirs-only crypt:ginadmin-backups/sets | sed 's:/$::' | sort | tail -1)
mkdir -p /root/recover/ginadmin
rclone --config /etc/sokoladas-staging/backup/rclone.conf \
  copy "crypt:ginadmin-backups/sets/$SET" /root/recover/ginadmin
cd /root/recover/ginadmin && sha256sum -c sha256sums.txt
tar -xzf workspace.tar.gz -C /root/recover/ginadmin-tree
git -C /root/recover/ginadmin-tree fsck --connectivity-only
```

The archive excludes `.credentials/`, temporary files and OpenCode runtime data.
Restore it to `/home/marijus/ginAdmin` with the original ownership if the
workspace is needed; the Git history and all task records are inside.

## 4. Restore Sokoladas (PostgreSQL)

Pick a verified set:

```sh
SET=$(rclone --config /etc/sokoladas-staging/backup/rclone.conf \
  lsf --dirs-only crypt:sokoladas-backups/sets | sed 's:/$::' | sort | tail -1)
mkdir -p /root/recover/sokoladas
rclone --config /etc/sokoladas-staging/backup/rclone.conf \
  copy "crypt:sokoladas-backups/sets/$SET" /root/recover/sokoladas
cd /root/recover/sokoladas && sha256sum -c sha256sums.txt
tar -xzf config.tar.gz -C config
```

The set contains `db.dump`, `media.tar.gz`, `metadata.json`,
`config/etc/hostenv/`, `config/etc/secrets/`, `config/state/applied.json`,
`config/release-manifest.json`, `config/compose.yaml` and
`config/template-VERSION`.

1. **Host configuration and secrets.** Copy `config/etc/hostenv/*` to
   `/etc/sokoladas-staging/hostenv/` and `config/etc/secrets/*` to
   `/etc/sokoladas-staging/secrets/`, preserving ownership and modes (`cp -a`).
2. **Trusted template.** Check out the commit in `config/template-VERSION` and
   install it:
   ```sh
   git checkout "$(cat /root/recover/sokoladas/config/template-VERSION)"
   sudo deploy/entrypoint/install-template.sh deploy /etc/sokoladas-staging/hostenv
   ```
3. **Backup tooling.** Install the scripts and units. Because `rclone.conf`
   already exists, the installer does not generate a new crypt password:
   ```sh
   sudo backup/install-backup.sh --enable-timer
   sudo backup/sapiensmetric-backup-install.sh --enable-timer
   ```
4. **Stage the recorded release.** Provide the manifest from the backup; the
   entry point validates the pinned digests and the release id:
   ```sh
   sudo install -o root -g root -m 0755 deploy/entrypoint/sokoladas-deploy /usr/local/sbin/sokoladas-deploy
   sudo install -o root -g root -m 0440 deploy/entrypoint/90-sokoladas-deploy /etc/sudoers.d/90-sokoladas-deploy
   RELEASE=$(python3 -c 'import json,sys;print(json.load(open(sys.argv[1]))["releaseId"])' \
     /root/recover/sokoladas/config/release-manifest.json)
   sudo /usr/local/sbin/sokoladas-deploy stage "$RELEASE" < /root/recover/sokoladas/config/release-manifest.json
   ```
5. **Start an empty database and restore the dump.** Start only the `db`
   service from the staged release, wait for health, then restore into the
   existing `sokoladas_staging` database. Roles and the database are created by
   the reviewed `db/init` scripts on first boot.
   ```sh
   # with the staged release's env files loaded (images.env, smtp.env, google.env)
   sudo docker compose -p sokoladas-staging -f "/opt/sokoladas-staging/releases/$RELEASE/compose.yaml" up -d --wait db
   sudo docker exec -i sokoladas-staging-db-1 pg_restore -U postgres -d sokoladas_staging \
     --no-owner --no-privileges --exit-on-error < /root/recover/sokoladas/db.dump
   ```
6. **Restore media.** Extract into the fixed volume and keep the application
   UID:
   ```sh
   sudo tar -xzf /root/recover/sokoladas/media.tar.gz \
     -C /var/lib/docker/volumes/sokoladas-staging_media_data/_data
   sudo chown -R 10001:10001 /var/lib/docker/volumes/sokoladas-staging_media_data/_data/products
   ```
7. **Start the recorded release** (migrations are idempotent against the
   restored schema):
   ```sh
   sudo /usr/local/sbin/sokoladas-deploy release "$RELEASE"
   ```

The database dump records the only extension in use (`plpgsql`) and the roles
to recreate (`sokoladas_app`, `sokoladas_migration`). `pg_restore
--no-owner --no-privileges` matches the verified isolated restore.

## 5. Restore SapiensMetric (MySQL)

```sh
SET=$(rclone --config /etc/sokoladas-staging/backup/rclone.conf \
  lsf --dirs-only crypt:sapiensmetric-backups/sets | sed 's:/$::' | sort | tail -1)
mkdir -p /root/recover/sapiensmetric
rclone --config /etc/sokoladas-staging/backup/rclone.conf \
  copy "crypt:sapiensmetric-backups/sets/$SET" /root/recover/sapiensmetric
cd /root/recover/sapiensmetric && sha256sum -c sha256sums.txt
tar -xzf config.tar.gz -C config
```

The set contains `db.sql.gz`, `compose.yaml`, `images.env`, `hostenv`,
`etc/secrets/` and `state/SOURCE_COMMIT`. There is no separate persistent file
volume; MySQL is the only stateful component.

1. Install `/opt/sapiensmetric-review/compose.yaml`, `images.env` and `hostenv`,
   and `/etc/sapiensmetric/secrets/*` (preserve modes).
2. Ensure the shared edge network exists (it is created by the Sokoladas
   Compose project; otherwise `sudo docker network create sokoladas-staging_edge`).
3. Start MySQL, wait for health, then load the dump into the database named by
   `MYSQL_DATABASE` in `hostenv` (recorded here as `sapiensmetric_review`):
   ```sh
   sudo docker compose -p sapiensmetric-review --project-directory /opt/sapiensmetric-review up -d --wait db
   gunzip -c /root/recover/sapiensmetric/db.sql.gz | \
     sudo docker exec -i sapiensmetric-review-db-1 sh -c \
       'MYSQL_PWD="$(cat /run/secrets/mysql_root_password)" exec mysql -uroot sapiensmetric_review'
   ```
4. Start the API and verify readiness:
   ```sh
   sudo docker compose -p sapiensmetric-review --project-directory /opt/sapiensmetric-review up -d api
   curl -fsS https://api.sapiensmetric.eu/health/ready
   ```

The SapiensMetric API joins `sokoladas-staging_edge` with the stable alias
`sapiensmetric-api`; the Sokoladas Nginx proxy serves `api.sapiensmetric.eu`.

## 6. Verify the rebuilt host

```sh
cd /home/marijus/ginAdmin   # recovered workspace, optional
sudo ./scripts/verify-backup-dr.sh
curl -fsS -o /dev/null -w '%{http_code}\n' https://sokoladas.eu/
curl -fsS -o /dev/null -w '%{http_code}\n' https://sokoladas.eu/api/auth/me   # 401
curl -fsS https://api.sapiensmetric.eu/health/ready
systemctl list-timers 'sokoladas-backup.timer' 'sapiensmetric-backup.timer' 'ginadmin-backup.timer'
```

Run a fresh backup and an isolated restore on the new host before trusting it:

```sh
sudo /usr/local/sbin/sokoladas-backup run
sudo /usr/local/sbin/sokoladas-restore-verify run <new-set>
sudo /usr/local/sbin/sapiensmetric-backup run
sudo /usr/local/sbin/sapiensmetric-restore-verify run <new-set>
```

## Known limitations

- The complete rebuild has not been performed on a new VM; OCI resource
  creation and certificate reissuance remain manual.
- The Sokoladas live restore (step 4.5) is a reviewed procedure, not an
  exercised one; only the isolated `sokoladas-restore-verify` path is proven.
- The SapiensMetric installer (`install-closed-review.sh`) is not in this
  repository. Recovery relies on the compose/hostenv/secrets archive inside the
  encrypted backup, which is sufficient to recreate the stack.
- Losing the owner's crypt password/salt makes every set unreadable. The owner
  confirmed the offline recovery bundle and offline decryption on 2026-12-13
  (LOCAL-002); keep it independent of the VM.
- The live rclone token can delete all remote sets; the owner confirmed an
  independent encrypted copy on 2026-12-13 (LOCAL-002). Keep it current.
- A normal reboot of the current host recovered both stacks automatically
  (2026-12-13). That proves restart policies and boot ordering on this host, not
  a replacement-host rebuild or OCI/DNS provisioning.
