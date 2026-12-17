# Interfaces

Everything homelab-atlas reads, exposes or runs. homelab-atlas has no HTTP API of its own; the apps' web UIs
and APIs are documented by their projects.

## Settings

### `.env`

Read by `docker compose` from `.env` next to `compose.yaml` (template: [`.env.example`](../.env.example)). A
setting marked required stops `docker compose` with an error naming it when it's missing.

| Setting | Required | Example | Meaning |
| --- | --- | --- | --- |
| `PUID`, `PGID` | yes | `1000` | User and group the apps run as and write files as. Must be able to read and write `MEDIA_ROOT` and `CONFIG_ROOT`. |
| `TZ` | yes | `Etc/UTC` | Time zone (tz database name) for logs and schedules. |
| `UMASK` | no (default `002`) | `002` | File creation mask inside the linuxserver.io apps; `002` keeps files group-writable without making them world-writable. |
| `MEDIA_ROOT` | yes | `/srv/media` | Host directory with downloads and media on one filesystem, mounted at `/media` in Radarr, Sonarr, Lidarr, Bazarr and SABnzbd. |
| `CONFIG_ROOT` | yes | `/srv/config` | Host directory with every app's own data, one folder per app named after its service, owned by `PUID:PGID`: `<app>/config` (settings, API key and database) for `radarr`, `radarr4k`, `sonarr`, `sonarr4k`, `lidarr`, `bazarr`, `bazarr4k`, `sabnzbd` and `recyclarr`, mounted at `/config`; Seerr's `seerr/config`, mounted at `/app/config`; and `radarr/scripts`, `radarr4k/scripts` (custom scripts), mounted at `/scripts`. Also holds Dozzle's root-owned certificate files under `dozzle/certs` and Recyclarr's API key under `recyclarr/secrets`. Holds every app's API key: back it up. Never inside `/var/lib/docker/volumes` ([installing.md](installing.md#where-data-lives)). |
| `SABNZBD_INCOMPLETE_PATH` | yes | `/srv/downloads/incomplete` | Host directory where SABnzbd assembles downloads before they're complete, mounted at `/incomplete` (its temporary download folder). May be another disk or share; not backed up. |
| `STACK_SUBNET` | no (default `172.25.0.0/16`) | `172.25.0.0/16` | Address range of the stack's own network, fixed so a host firewall rule that allows it keeps matching when Compose recreates the network ([installing.md](installing.md#firewall)). A private range no other Docker network or LAN on the host uses. Changing it recreates the network, so every service restarts. |
| `COMPOSE_PROFILES` | no (missing or empty = the core services only) | `4k,music,requests,logs,autoheal` | The optional services to run, as Compose profiles, comma-separated (read by Compose itself, not by `compose.yaml`): `4k` (`radarr4k`, `sonarr4k`, `bazarr4k`), `music` (`lidarr`), `requests` (`seerr`), `logs` (`dozzle`), `autoheal` (`autoheal`, `socket-proxy`). `radarr`, `sonarr`, `bazarr`, `sabnzbd` and `recyclarr` always run. `.env.example` turns on every profile. Backups follow it: restore with the value the backup was taken with ([installing.md](installing.md#optional-services)). |

### `autoheal.env`

Read by the `autoheal` service (template: [`autoheal.env.example`](../autoheal.env.example)); optional, mode
`600`, gitignored.

| Setting | Meaning |
| --- | --- |
| `AUTOHEAL_WEBHOOK_URL` | Where autoheal posts a notice each time it restarts a container (a secret; the setting was called `WEBHOOK_URL` before the move to `tmknight/docker-autoheal`, and the old name is ignored). A Discord channel webhook works as is; the message starts with the Docker host's name; empty or missing = log only |

### `seerr.env`

Read by the `seerr` service (template: [`seerr.env.example`](../seerr.env.example)); optional, mode `600`,
gitignored. Without it Seerr keeps its SQLite database in `CONFIG_ROOT/seerr/config/db`. With it, Seerr uses a
PostgreSQL database instead; Seerr reads these only from its environment (there is no file variant for the
password). After creating or changing it, recreate the service (`docker compose up -d seerr`).

| Setting | Meaning |
| --- | --- |
| `DB_TYPE` | `postgres` to use PostgreSQL |
| `DB_HOST`, `DB_PORT` | The server (port `5432` by default) |
| `DB_NAME`, `DB_USER` | The database and its login, created beforehand (Seerr doesn't create them) |
| `DB_PASS` | The login's password (a secret) |
| `DB_USE_SSL` | `true` to encrypt the connection |
| `DB_SSL_REJECT_UNAUTHORIZED` | `false` for a server with a self-signed certificate; otherwise leave it `true` and set `DB_SSL_CA_FILE` to the server's CA certificate |

Seerr doesn't move its data. To keep it, stop Seerr after one start on the empty database (it creates its tables)
and copy the data with pgloader (`data only`, `quote identifiers`), following
[Seerr's guide](https://docs.seerr.dev/extending-seerr/database-config). Two things to know: the `migrations`
table holds each engine's own migration names, so leave the PostgreSQL rows in place and don't copy SQLite's
(otherwise Seerr reruns every migration at its next start); and a date Seerr once stored as `NaN` text in SQLite
can't be loaded, so set any such value to `NULL` in a copy of the SQLite file first. Compare each table's row count
and the foreign keys with a freshly created database afterwards. Removing `seerr.env` goes back to the SQLite file,
without what was written to PostgreSQL in between.

### `backup.env`

Read by `scripts/scheduled-backup.sh` (template: [`backup.env.example`](../backup.env.example)); optional, mode
`600`, gitignored. Read as data (`KEY=value` lines), never sourced; an unknown key is an error. `BACKUP_ENV_FILE`
names another file.

| Setting | Meaning |
| --- | --- |
| `BACKUP_DIR` | Where backups are written (default `backups` in the checkout) |
| `BACKUP_KEEP` | How many backups are kept in `BACKUP_DIR`, the newest (default `3`) |
| `BACKUP_REMOTE` | Where each backup is copied with rsync, such as `backup-host:/volume1/atlas-backups`; empty = no copy off the host |
| `BACKUP_REMOTE_KEEP` | How many backups are kept at `BACKUP_REMOTE`, the newest (default `30`) |
| `BACKUP_PING_URL` | An Uptime Kuma push URL (a secret), told `up` after a good run and `down` after a failed one; empty = no reports |
| `BACKUP_AGE_RECIPIENT` | An age public key (`age1...`). When set, the copy at `BACKUP_REMOTE` is only `backup.tar.age` (the backup directory as one tar archive, encrypted to that key) and its `SHA256SUMS`; `age -d -i <private key> backup.tar.age \| tar -x` gives back the backup directory that `scripts/restore.sh` reads. Needs `age` on the host; empty = the backup is copied as it is |

## Services and ports

| Service | Profile | Image | Host port → container | Web UI |
| --- | --- | --- | --- | --- |
| `radarr` | none (always runs) | `lscr.io/linuxserver/radarr` | 7878 → 7878 | yes |
| `radarr4k` | `4k` | `lscr.io/linuxserver/radarr` | 17878 → 7878 | yes |
| `sonarr` | none (always runs) | `lscr.io/linuxserver/sonarr` | 8989 → 8989 | yes |
| `sonarr4k` | `4k` | `lscr.io/linuxserver/sonarr` | 8988 → 8989 | yes |
| `lidarr` | `music` | `lscr.io/linuxserver/lidarr` | 8686 → 8686 | yes |
| `bazarr` | none (always runs) | `lscr.io/linuxserver/bazarr` | 6767 → 6767 | yes |
| `bazarr4k` | `4k` | `lscr.io/linuxserver/bazarr` | 6768 → 6767 | yes |
| `sabnzbd` | none (always runs) | `lscr.io/linuxserver/sabnzbd` | 8080 → 8080 | yes |
| `recyclarr` | none (always runs) | `recyclarr/recyclarr` | none | not published (syncs daily at midnight, `TZ`) |
| `seerr` | `requests` | `ghcr.io/seerr-team/seerr` | 5055 → 5055 | yes (requests; signs in with Plex) |
| `dozzle` | `logs` | `amir20/dozzle` | 7007 → 7007 | no (agent for the Dozzle hub on another host) |
| `autoheal` | `autoheal` | `ghcr.io/tmknight/docker-autoheal` | none | no (restarts unhealthy services) |
| `socket-proxy` | `autoheal` | `lscr.io/linuxserver/socket-proxy` | none (internal network `docker-proxy`) | no |

A service with a profile runs only when `COMPOSE_PROFILES` names it ([`.env`](#env)). Ports are published on every
host interface. Exact versions and digests are in [`compose.yaml`](../compose.yaml).

## Volumes and mounts

| Container path | Host source | Services |
| --- | --- | --- |
| `/config` | `CONFIG_ROOT/<app>/config` | the LinuxServer apps and Recyclarr |
| `/app/config` | `CONFIG_ROOT/seerr/config` | seerr (SQLite by default, or external PostgreSQL via `seerr.env`) |
| `/media` | `MEDIA_ROOT` | the *arr apps, Bazarr, SABnzbd |
| `/scripts` | `CONFIG_ROOT/<app>/scripts` | radarr, radarr4k |
| `/incomplete` | `SABNZBD_INCOMPLETE_PATH` | sabnzbd |
| `/var/run/docker.sock` (read-only) | the Docker socket | dozzle, socket-proxy (allowed exceptions, see below) |
| `/run/secrets/recyclarr_api_key` (read-only; Docker secret) | `CONFIG_ROOT/recyclarr/secrets/api_key`, owned by `PUID:PGID` ([installing.md](installing.md#recyclarrs-api-key)) | recyclarr (`RECYCLARR_API_KEY_FILE` points at it) |
| `/run/secrets/dozzle_cert`, `/run/secrets/dozzle_key` (read-only; Docker secrets) | `CONFIG_ROOT/dozzle/certs/dozzle_cert.pem` and `dozzle_key.pem`, owned by root ([installing.md](installing.md#dozzles-certificate)) | dozzle (`DOZZLE_CERT`, `DOZZLE_KEY` point at them) |

`socket-proxy` and `autoheal` share the internal network `docker-proxy`, which has no route out and nothing
published; autoheal also joins the default network, to reach its webhook.

## Labels

| Label | Meaning |
| --- | --- |
| `org.honeybeartech.atlas.allow.<rule>` | Lets one service break one policy rule; the value is the reason, and must not be empty. Rules: `image`, `digest`, `latest`, `build`, `privileged`, `no-new-privileges`, `cap-drop`, `cap-add`, `host-network`, `host-pid`, `docker-socket`, `devices`, `healthcheck` ([security.md](security.md#policy)). In use: `dozzle` and `socket-proxy` (`docker-socket`), `autoheal`: none now. |
| `autoheal.monitor.enable` | `"true"` on every service autoheal may restart when its health check fails (every app service and socket-proxy). |
| `org.honeybeartech.atlas.backup.skip` | Container paths (comma-separated, exact) that `scripts/backup.sh` never archives and `scripts/restore.sh` refuses to write, even if a backup lists them: data too large to back up here or disposable. In use: `/media` on every service that mounts it, and `/incomplete` on SABnzbd, so a backup holds only the apps' `/config`, Recyclarr's `/config` and Radarr's `/scripts`. |
| `org.honeybeartech.atlas.backup.exclude` | Paths inside a service's data mounts (comma-separated, exact container paths, at any depth) that `scripts/backup.sh` leaves out of the mount's archive and `scripts/restore.sh` leaves in place. A path that isn't inside one of the service's data mounts, or contains `..` or a pattern character (`*?[\`), makes both fail before anything stops. In use: `/config/MediaCover` (posters the app downloads again) on Radarr, Radarr 4K, Sonarr, Sonarr 4K and Lidarr; `/app/config/logs` on Seerr (its rotated logs). |

## Commands

| Command | Does |
| --- | --- |
| `docker compose up -d` / `down` / `ps` / `logs <service>` | Runs and inspects the stack |
| `make check` | `docker compose --profile '*' config --format json \| python scripts/check_compose.py`: the policy check, over the services of every profile, whichever `COMPOSE_PROFILES` turns on (as in CI, the image scan and the release SBOM) |
| `python scripts/check_compose.py [FILE] [--sbom OUT]` | Checks a resolved Compose config (from `FILE` or stdin); `--sbom` also writes a CycloneDX 1.6 SBOM of the images. Exit 0 = no violations, 1 = violations (one line each), 2 = unreadable input |
| `make test`, `make lint` | The checker's tests and the linters |
| `scripts/backup.sh [DIR]` | Refuses to run (exit 1, before it stops or writes anything) while `COMPOSE_PROFILES` names something that isn't a profile, or while a service whose profile is off still has a container of this project, naming the services, their profiles and the fix. Archives the data mounts of every service Compose runs, the core ones and those of the profiles `COMPOSE_PROFILES` turns on (every read-write volume or bind mount except the Docker socket, anonymous volumes and the paths in the service's `backup.skip` label; a mount inside another mount is archived on its own and left out of the outer archive), `.env` and any `<service>.env` into `DIR` (default `backups/<date>-<time>`, gitignored) as `<service>--<path>.tar.gz` (such as `radarr--config.tar.gz`), with a `MANIFEST` (tab-separated: archive, service, container path, source, image), `NETWORKS` (the address range of each network the stack uses but doesn't create), `VERSION` (the checkout's `git describe`) and `SHA256SUMS`, all mode `600`. Each service is stopped only while its own mounts are copied and started again (with any service Compose stopped along with it) before the copies are compressed (with `pigz` when it's installed, else `gzip`). Leaves out the paths a service's `org.honeybeartech.atlas.backup.exclude` label lists. On a host with the pull agent (a `homelab-pull/atlas` directory under `$HOMELAB_PULL_STATE_DIR`, by default `$XDG_STATE_HOME` or `~/.local/state`), it first takes the agent's deploy lock (`atlas/lock` there, with `flock`), waiting up to 30 minutes for a deploy in progress (then exit 1, nothing changed), and holds it until it exits. If stopping a service fails while its container is still on its way down (a process stuck writing to a network share can outlast Docker's stop), it waits up to `BACKUP_STOP_WAIT` seconds (default 120) for the container to exit and carries on; if it still runs then, the backup fails, and the services are started again only after a second wait. Fails, naming them, if any service that was running when it began isn't running again at the end. Exit 0 = backup complete |
| `scripts/restore.sh [--yes] DIR [SERVICE...]` | Verifies `DIR/SHA256SUMS`, checks the `MANIFEST`, creates missing containers, asks for confirmation (unless `--yes`), stops the services, recreates a service's container if it predates `compose.yaml`, replaces the contents of each listed mount with its archive (owners and modes kept), and starts what was running. Each archive goes to what the service mounts at that container path now, whatever the `MANIFEST` names as its source (so a backup of a Docker volume restores into a config directory), and a missing directory is created. Writes only mounts the service still has read-write; never the Docker socket, a path in the service's `backup.skip` label (`/media`, `/incomplete`), another mount inside the one it restores, or a path in its `backup.exclude` label. A service that bind-mounts a folder inside a mount it restores is stopped and started again with it, so it doesn't keep the replaced folder. Reads only backups made by this version or later (older ones: the previous release's `restore.sh`). Holds the pull agent's deploy lock from the start, as `scripts/backup.sh` does. Refuses, before changing anything, a name in `COMPOSE_PROFILES` that isn't a profile, and a service to restore whose profile isn't in `COMPOSE_PROFILES`, which it names: restore with the `COMPOSE_PROFILES` the backup was taken with (it's in the backup's `env/.env`; a backup from before the profiles has none and needs every profile), or name only the services to restore. An encrypted copy is decrypted first ([rebuilding.md](rebuilding.md)) |
| `scripts/scheduled-backup.sh` | `scripts/backup.sh`, then a copy to `BACKUP_REMOTE` (`SHA256SUMS` last; with `BACKUP_AGE_RECIPIENT`, only the encrypted `backup.tar.age` and its `SHA256SUMS`), pruning to the newest `BACKUP_KEEP` / `BACKUP_REMOTE_KEEP`, and a report to `BACKUP_PING_URL` ([`backup.env`](#backupenv)). Run nightly by `deploy/systemd/homelab-atlas-backup.timer` (03:00). Exit 0 = backed up and copied |
| `make smoke` | `scripts/smoke-test.sh`: starts every service (of every profile; `SMOKE_PROFILES` names others, as `COMPOSE_PROFILES` does, and empty runs the core services only: CI runs it with every profile, then with none) under a separate Compose project with throwaway directories (owned by `PUID:PGID`, mode 0755, as on a host), volumes and networks (from `.env.example`), no fixed container names, no published ports and no env files; waits until all are healthy, round-trips a backup and restore over every data mount (checking that skipped mounts and excluded paths are neither archived nor overwritten, and that an app's config restores through a container made from older settings into a config directory that was removed, and that a test container that mounts a folder inside another app's data is started again with it), runs the scheduled backup against a stand-in backup server (and, when `age` is installed, the encrypted copy: only the archive and its checksums leave, the right key opens it, another key doesn't), makes a test container unhealthy and checks that autoheal restarts it (when autoheal runs), then removes what it created. A stack's own steps, when it has any, are in `scripts/smoke-stack.sh` (`smoke_prepare`, `smoke_check`); a `*_SUBNET` setting gets a free address range. Exit 0 = all passed |

## Outbound connections

From the host: the image registries (`lscr.io`, `ghcr.io`, Docker Hub) on `docker compose pull`. From the apps:
the indexers, the Usenet provider and metadata services they're configured for; Recyclarr fetches the TRaSH
Guides from GitHub and calls the Radarr and Sonarr APIs. The scheduled backup connects to `BACKUP_REMOTE` (rsync
over SSH) and `BACKUP_PING_URL` (HTTPS), when they're set.

## Release files

Each GitHub Release has `homelab-atlas-<version>.tar.gz` (source, with `LICENSE`),
`homelab-atlas-<version>.cdx.json` (CycloneDX SBOM of the pinned images), `SHA256SUMS` and its Sigstore
bundle, and SLSA provenance ([verifying-releases.md](verifying-releases.md)).
