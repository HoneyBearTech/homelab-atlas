# Changelog

All notable changes to homelab-atlas are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Recyclarr is now 9.1.0 (from 8.8.1). It runs as a server instead of a cron job and still syncs daily at midnight.
  It reads an API key from a Docker secret, its health check asks the server, and the `RECYCLARR_CREATE_CONFIG`
  setting, which version 9 ignores, is gone. Its API and web page aren't published.
- Renovate may open its weekly updates during the whole of Monday instead of only 06:00 to 10:00 UTC, a window
  its runs could miss. New major versions of the apps no longer merge by themselves: Renovate opens the pull
  request and the maintainer merges it.
- Renovate's periodic refresh of the whole `requirements-dev.txt` is off, so tool updates can't skip the three-day
  wait: the tools move one at a time through ordinary updates, which wait.
- autoheal is now `ghcr.io/tmknight/docker-autoheal` 0.14.1 (pinned by digest, run as `65534:65534`) instead of
  `willfarrell/autoheal`, whose Alpine 3.18 base is end of life. The opt-in label is `autoheal.monitor.enable:
  "true"` (was `autoheal: "true"`), and `socket-proxy` also answers `GET /info` (`INFO: 1`; read-only, but it reveals host details such as the kernel, OS and daemon settings). The `latest`
  policy exception is gone. **Upgrading:** rename `WEBHOOK_URL` to `AUTOHEAL_WEBHOOK_URL` in `autoheal.env`;
  until then restarts happen without a notice, and the notice now starts with the Docker host's name. **Deploying
  restarts every monitored service once** (the label change recreates the 12 monitored services besides
  `socket-proxy`, with unchanged images): a short interruption, after which autoheal watches them again
  ([upgrading](docs/upgrading.md#replacing-autoheal-the-autoheal-profile)). Closes #109.

### Added

- Renovate keeps `.pre-commit-config.yaml` current (hook revs pinned by commit SHA, and the actionlint image),
  groups each tool's two pins (`requirements-dev.txt` and the hook), waits three days after a new version's release
  before proposing it (image rebuilds and vulnerability fixes skip the wait), and leaves the smoke test's runner
  label (`ubuntu-24.04`, the server's release) alone. The pre-commit `ruff` hook matches `requirements-dev.txt`
  (0.17.5). `docs/dependencies.md` now matches what Renovate does.
- A rehearsal of the documented rebuild (`scripts/rehearse-rebuild.sh`, workflow "Rebuild rehearsal": weekly, on
  demand, and on pull requests that change `docs/rebuilding.md`, `scripts/`, `compose.yaml` or `.env.example`; not
  a required check). On a fresh Ubuntu 24.04 machine it starts the stack with throwaway settings, takes the nightly
  backup with an encrypted copy off the host, throws everything away, then runs the steps marked in
  `docs/rebuilding.md` from a clean clone and checks that every service is healthy with its data, API keys and
  settings back. The commands come from the doc itself, so a step that stops working fails the rehearsal; what only
  a real host can check (the NAS mount, the real backup server and key, the apps' screens) is listed in
  [docs/rebuilding.md](docs/rebuilding.md#what-the-rehearsal-covers).
- An optional `seerr.env` (template `seerr.env.example`, mode `600`, gitignored) for Seerr's database on a
  PostgreSQL server: Seerr reads its database settings, the password among them, only from its environment. Without
  the file nothing changes (SQLite, as before); the nightly backup copies it with the other settings files. Moving
  the existing data over is a separate step ([docs/interfaces.md](docs/interfaces.md#seerrenv)).
- **Seerr** (`seerr`, `ghcr.io/seerr-team/seerr` v3.5.0, port 5055): the request front end that succeeded Overseerr
  and Jellyseerr. It sends requests to Radarr and Sonarr (4K requests to the 4K instances) by service name and checks
  Plex on its host's address. Hardened like Recyclarr: runs as `PUID:PGID` under `init`, read-only root filesystem,
  no capabilities, health check on `/api/v1/status`. Its data is in `CONFIG_ROOT/seerr/config`, backed up nightly
  without its logs. **Before deploying, create that directory as the `PUID` user** (Docker would create it owned by
  root, and Seerr couldn't write to it).
- An encrypted copy off the host for the scheduled backup: with `BACKUP_AGE_RECIPIENT` (an age public key) in
  `backup.env`, only `backup.tar.age` and its `SHA256SUMS` leave the host, and only the private key's holder can
  read them (`age -d -i <key> backup.tar.age | tar -x`). Needs `age` on the host; optional, and without it the
  backup is copied as before. The smoke test checks that only the archive leaves, that the key opens it into the
  backup `scripts/restore.sh` reads, and that another key doesn't.

### Upgrading

- **Make Recyclarr's API key in `CONFIG_ROOT/recyclarr/secrets/api_key` before deploying this**
  ([docs/installing.md](docs/installing.md#recyclarrs-api-key)), and have a backup: version 9 doesn't start without
  the key, and it moves its saved state, so the way back to version 8 is restoring Recyclarr's config directory. It
  also needs an x86-64 processor with SSE4.2 and POPCNT, which some virtual machine CPU types hide.
- **Add `COMPOSE_PROFILES=4k,music,requests,logs,autoheal` to `.env` before deploying this** (or only the profiles
  you use; see below). Without it Compose manages only Radarr, Sonarr, Bazarr, SABnzbd and Recyclarr: the other
  containers keep running as they are, but deploys stop updating them (Renovate's updates of those apps never reach
  them), and the nightly backup refuses to run, and reports the failure, until the line is there or those
  containers are removed. A profile name with a typo is caught the same way
  ([docs/upgrading.md](docs/upgrading.md#optional-services-profiles)). That check needs **Docker Compose 2.27.2 or
  later** (it was 2.24): with an older one the backup fails and says so.
- **Put the Dozzle certificate and key in `CONFIG_ROOT/dozzle/certs` before deploying this** (owned by root; the
  same pair on the Dozzle hub, which needs its own update: [docs/installing.md](docs/installing.md#dozzles-certificate)).
  Without them the Dozzle agent doesn't start. Once the agent has its pair, the hub reaches it only after it has
  the same one, so switch the agents and the hub one right after the other.
- **Move each app's config into its config directory before deploying this**, and **add `CONFIG_ROOT` to `.env`**
  (required; see `.env.example`). With each app stopped, copy the contents of its config volume
  (`<CONFIG_VOLUME_PREFIX><app>`; Sonarr 4K's `SONARR4K_CONFIG_VOLUME` if you set it) into
  `<CONFIG_ROOT>/<app>/config`, owned by `PUID:PGID`, for radarr, radarr4k, sonarr, sonarr4k, lidarr, bazarr,
  bazarr4k and sabnzbd, and leave the app stopped until this is deployed (what it writes to the volume after the
  copy is lost). For Radarr, for example:

  ```sh
  docker compose stop radarr
  . ./.env && docker run --rm --network none -v "${CONFIG_VOLUME_PREFIX}radarr:/from:ro" \
    -v "$CONFIG_ROOT/radarr/config:/to" busybox cp -a /from/. /to/
  ```

  `cp -a` keeps the files' owners. The old volumes aren't touched: remove them (`docker volume rm`) once the apps
  run from the directories, and drop `CONFIG_VOLUME_PREFIX` and `SONARR4K_CONFIG_VOLUME` from `.env` (they're no
  longer read). A deploy without `CONFIG_ROOT` stops at `docker compose config` and changes nothing.
- Backups taken while the config was in volumes (0.4.0 and later) restore as they are: `scripts/restore.sh` puts
  each app's archive into its config directory.
- **Move Recyclarr's config and Radarr's scripts under `CONFIG_ROOT` before deploying this.** With the app stopped,
  move the contents of each old folder into its new one, owned by `PUID:PGID`:

  | App | Old location | New location |
  | --- | --- | --- |
  | recyclarr | `RECYCLARR_CONFIG_PATH` | `CONFIG_ROOT/recyclarr/config` |
  | radarr | `APPDATA_ROOT/radarr/scripts` | `CONFIG_ROOT/radarr/scripts` |
  | radarr4k | `APPDATA_ROOT/radarr4k/scripts` | `CONFIG_ROOT/radarr4k/scripts` |

  For Recyclarr, for example:

  ```sh
  docker compose stop recyclarr
  . ./.env && mkdir -p "$CONFIG_ROOT/recyclarr/config" &&
    cp -a "$RECYCLARR_CONFIG_PATH/." "$CONFIG_ROOT/recyclarr/config/"
  ```

  Then drop `RECYCLARR_CONFIG_PATH` and `APPDATA_ROOT` from `.env` (they're no longer read), and remove the old
  folders once the apps run from the new ones. `CONFIG_ROOT` must be in `.env` before deploying (see above): a
  deploy without it stops at `docker compose config` and changes nothing. Never put `CONFIG_ROOT` inside
  `/var/lib/docker/volumes` ([docs/installing.md](docs/installing.md#where-data-lives)). Backups taken before this
  restore as they are: `scripts/restore.sh` puts Recyclarr's and Radarr's archives into the new folders.

- **Deploying the fixed network range recreates the stack's network once**: Compose stops every service, removes
  the network, creates it again with `STACK_SUBNET` (default `172.25.0.0/16`, the range an existing installation
  most likely has; compare `docker network inspect homelab-atlas_default`) and starts every service again. Set
  `STACK_SUBNET` in `.env` first if your network has another range that a firewall rule relies on. **Docker
  Compose 2.31 to 2.36 can't do this**: they recreate the network but then fail to start the containers ("network
  … not found") and keep failing on every later `up`. Check `docker compose version` first; with one of those, or
  if a deploy stopped with that error, run `docker compose down && docker compose up -d --wait` (2.30 and older, and
  2.37 and newer, are fine).

### Added

- `STACK_SUBNET` (optional, default `172.25.0.0/16`) fixes the address range of the stack's network, so a host
  firewall rule that allows it keeps matching when Compose recreates the network; before, Docker picked any free
  range. The install guide now says how to connect the apps to each other by service name, which needs no firewall
  rule, and why a firewall that denies incoming traffic drops the apps' calls to the host's own address
  ([docs/installing.md](docs/installing.md#connecting-the-apps)). The smoke test leaves the range to Docker, so it
  doesn't collide with an installation on the same host.
- `scripts/backup.sh` and `scripts/restore.sh` take the pull agent's deploy lock before they stop or create anything,
  and hold it until they exit, so a deploy can't start a service a backup has stopped or recreate one in the middle
  of a restore. The agent skips its runs meanwhile and catches up afterwards. A deploy in progress is waited for (up
  to 30 minutes, then the script fails without changing anything). On a host without the agent (no
  `homelab-pull/atlas` state directory) nothing changes ([docs/upgrading.md](docs/upgrading.md#following-main)).

### Changed

- **The optional services are Compose profiles**, turned on by `COMPOSE_PROFILES` in `.env`: `4k` (Radarr 4K,
  Sonarr 4K, Bazarr 4K), `music` (Lidarr), `requests` (Seerr), `logs` (the Dozzle agent) and `autoheal` (autoheal
  and its socket proxy). Radarr, Sonarr, Bazarr, SABnzbd and Recyclarr always run. `.env.example` turns on every
  profile, so a new installation runs the whole stack as before. The policy check, the image pre-pull, the image
  scan and the release SBOM cover every profile, whichever an installation runs. Backups and restores follow
  `COMPOSE_PROFILES`: restore with the value the backup was taken with, and `scripts/restore.sh` refuses, naming
  it, a service whose profile is off (for a backup from before the profiles, which has no `COMPOSE_PROFILES`, it
  says to turn on every profile). Both refuse a name in `COMPOSE_PROFILES` that isn't a profile, and
  `scripts/backup.sh` refuses to run, before it stops anything, while a service whose profile is off still has a
  container, so a missing or mistyped `COMPOSE_PROFILES` can't make the nightly backups leave data out while they
  report success and rotate the complete ones away. The smoke test runs twice in its job: with every profile, then with the core
  services only (`SMOKE_PROFILES`) ([docs/installing.md](docs/installing.md#optional-services)).
- **Renovate replaces Dependabot for version updates.** `.github/dependabot.yml` and the Dependabot auto-merge
  workflow are gone; Renovate (`.github/renovate.json5`) proposes the same updates on the same Monday schedule and
  merges patch, minor and major updates and image rebuilds once every required check passes, as before. It also
  proposes the images that workflow steps and the backup scripts run, which were bumped by hand until now, and
  those merge automatically too. Dependabot alerts stay on.

- **Lidarr moves from 3.1.0.4875 to 3.1.6.5079**, now Lidarr's newest stable release (it was a pre-release when
  [docs/dependencies.md](docs/dependencies.md#current-findings) last looked). It bundles .NET 8.0.27 instead of
  8.0.12, which fixes CVE-2025-55315 (request smuggling); CVE-2026-88092 and CVE-2026-70188 stay open until a
  release ships .NET 8.0.32. Starting it migrates Lidarr's database, and an older image
  usually won't start on a migrated one: [docs/upgrading.md](docs/upgrading.md) covers rolling back from a backup.
- Every app's own data now lives in one folder per app under `CONFIG_ROOT`, the same layout as the other homelab
  stacks: Recyclarr's config moves to `CONFIG_ROOT/recyclarr/config` and Radarr's and Radarr 4K's custom scripts to
  `CONFIG_ROOT/<app>/scripts` (the maintainer's decision, 2026-10-15), so the settings `RECYCLARR_CONFIG_PATH` and
  `APPDATA_ROOT` are gone. The docs now warn never to point a path setting into `/var/lib/docker/volumes` or keep app
  data in named volumes: `docker volume prune` deletes a volume no container mounts as one, even one whose `_data`
  folder a service bind-mounts ([docs/installing.md](docs/installing.md#where-data-lives)).
- Each app's config (settings, API key and database) moves from a Docker volume to a config directory on the host,
  `CONFIG_ROOT/<app>/config`, still mounted at `/config` (the maintainer's decision, 2026-10-14). The new required
  setting `CONFIG_ROOT` replaces `CONFIG_VOLUME_PREFIX` and `SONARR4K_CONFIG_VOLUME`, and `compose.yaml` no longer
  declares any volumes. `scripts/restore.sh` writes each archive to what the service mounts at that container path
  now, creating a missing directory and recreating a container that predates `compose.yaml`, so backups of the old
  volumes restore into the new directories ([docs/installing.md](docs/installing.md#where-data-lives)).
- Docs: the maintainer's server now follows `main` with a pull agent instead of running a release tag, so a merge
  deploys within about two minutes, Dependabot's automatic merges included. Rollback is a revert pull request; a
  server is held on a version by checking out that commit, which pauses the agent. Release tags stay as signed,
  verified snapshots ([docs/upgrading.md](docs/upgrading.md#following-main)).
- Dependabot's major updates now merge automatically too, once every required check passes (the maintainer's
  decision, 2026-10-14), so they deploy unattended with the nightly backup behind them; a revert doesn't undo a
  data migration, so that backup is the way back. An update Dependabot can't classify still waits for the
  maintainer ([docs/dependencies.md](docs/dependencies.md#tracking-dependencies)).
- The smoke test runs a stack's own steps from `scripts/smoke-stack.sh` when that exists (`smoke_prepare` before the
  services start, `smoke_check` once they are healthy and again after the restore), gives a `*_SUBNET` setting a free
  address range, and leaves a service with Docker secrets out of the restore's "recreated with older settings" check.
  None of these is in use here; they keep the homelab stacks' tooling the same.

### Fixed

- The smoke test's restore into a removed config directory also runs for a stack built from this one where only one
  app keeps its data in `CONFIG_ROOT/<app>/config`; it used to fail with "no app keeps its /config in
  CONFIG_ROOT/<app>/config". Atlas has ten such apps and isn't affected.
- CI's smoke test always logs out of Docker Hub after pulling the images, also when it pulled anonymously on a runner
  image that comes with a Docker Hub entry of its own.
- **The Dozzle agent keeps the notification settings the Dozzle hub sends it in memory** (`/data` is a tmpfs now).
  It saves them to `/data`, which was part of its read-only root filesystem, so each time the hub started the agent
  logged "failed to save config: open ./data/notifications.yml: read-only file system" and "Could not remove cloud.yml
  on agent", and the hub "Failed to broadcast notification config to agent". The hub keeps these settings itself and
  sends them again each time it starts, so nothing is kept on disk or in the backups. The smoke test now starts a
  throwaway hub and checks that the agent takes its settings. Nothing to do on the host.

- `scripts/backup.sh` no longer leaves a service down when stopping it fails. A process that can't exit in time
  (stuck writing to a network share) made the stop fail while its container was still on its way down; the backup
  gave up, started the services again at once (Compose skipped the container, which still ran) and the service stayed
  stopped once it exited, as `restart: unless-stopped` doesn't restart after a stop. The rest of the backup and the
  copy off the host were never made. Now the backup waits up to `BACKUP_STOP_WAIT` seconds (default 120) for the
  container to exit and carries on; if it still runs then, the backup fails and waits once more before starting
  anything. Every service that was running when the backup began must be running again at the end, or the backup
  fails and names it (the scheduled backup reports that to the push monitor).
- SABnzbd gets a minute to stop (`stop_grace_period: 1m`) instead of Docker's 10 s, so it can finish writing to
  `/incomplete` and exit cleanly rather than be killed in the middle of a write. Deploying this recreates its
  container.
- `scripts/restore.sh` stops a service that bind-mounts a folder inside a mount it restores, and starts it again
  afterwards. Such a container kept seeing the folder the restore had replaced, deleted, until it restarted (found on
  homelab-hyperion, whose Steerhouse worker reads the API's Galaxy folder). No service here does that today; the smoke
  test now checks it with a test container that follows another app's folder.

### Security

- **The image-scan findings were triaged again on 15 November 2026.** Of the 468 open alerts, 20 are fixed by a
  Sonarr rebuild (Renovate proposes it on 16 November) and Dozzle v11.4.3 (on 23 November, after its three-day
  wait; the Dozzle hub has to move with the agent). 114 are dismissed as not reachable here, each with its reason,
  and 334 stay open until upstream ships fixes. Most of those are in the .NET runtimes bundled into Radarr and
  Lidarr (.NET 8) and Sonarr (.NET 6), both out of support. Radarr 7 and Sonarr 5, still prereleases, move to
  .NET 10; Lidarr has no release that does. The stack publishes every port on all of the host's addresses, so keep
  them reachable from the LAN only at the router or firewall, turn on each app's login, and use only trusted
  indexers and subtitle providers ([docs/dependencies.md](docs/dependencies.md#current-findings)).
- **The Dozzle agent no longer accepts the certificate built into every Dozzle image.** Dozzle v11.3.4 warned that
  the agent used that pair, which every copy of the image ships, so anyone on the LAN with a Dozzle image could
  connect to its port and read every container's log or control Docker through it. The agent now reads a pair of
  its own, shared only with the homelab's Dozzle hub, from Docker secrets in `CONFIG_ROOT/dozzle/certs` (owned by
  root, never committed or backed up), and doesn't start without it. The smoke test makes a throwaway pair and
  checks that the agent accepts a hub with it and refuses one with the built-in pair
  ([docs/installing.md](docs/installing.md#dozzles-certificate)).
- The Dozzle agent moves to v11.3.4 (built with Go 1.27.3), which fixes the image scan's Go `crypto/x509` finding
  (CVE-2026-111943) in v11.3.2. Dependabot didn't propose it: it holds back Docker Hub releases for a few days
  after they're published, and both v11.3.3 and v11.3.4 were still that new at its last run.
- Seerr 3.5.1 (Node.js 22.23.4, which stops trusting the compromised eMudhra intermediate certificates; newer
  OpenSSL and npm `tar`), and newer builds of Lidarr (`3.1.0.4875-ls45`: libX11), Bazarr (`v1.6.2-ls369`: Expat,
  Pillow 13.0.0) and SABnzbd (`5.1.3-ls278`: Expat) under the same version tags. They fix 8 of the 505 open
  image-scan findings (and 19 Pillow ones the next scan would have reported in Bazarr), none of them critical.
- The image-scan findings were triaged again on 22 October 2026: 497 stay open, waiting for upstream, 32 of them
  critical (in the .NET runtimes bundled into Lidarr and Radarr, and in Seerr's Next.js, handlebars and
  proxy-addr). Three of the critical ones are reachable here: two request-smuggling flaws in the web server that
  Lidarr and Radarr bundle (one of them in Lidarr only), and, without signing in, Next.js's image optimizer in
  Seerr. Keep those apps on the LAN, or behind a reverse proxy with an allow-list, until upstream ships the fixes
  ([docs/dependencies.md](docs/dependencies.md#current-findings)).

## [0.4.0] - 2026-10-14

The backup scripts, smoke test and CI now follow homelab-ares, the template for the homelab stacks. A backup holds
the same data as before, in a new layout.

### Added

- Label `org.honeybeartech.atlas.backup.skip`: container paths a backup never archives and a restore refuses to
  write. Every app that mounts the media library carries `/media`, and SABnzbd also `/incomplete`.
- Every backup also records `NETWORKS` (the address range of each network the stack uses but doesn't create; none
  today) and `VERSION` (the release it was taken with).
- CI logs in to Docker Hub with a read-only token when the repository has one (pulls stay anonymous until then), and
  logs out before the smoke test starts any container. A `.gitlab-ci.yml` for a GitLab mirror of the repository
  (inactive until that mirror is set up).

### Changed

- `scripts/backup.sh` archives every read-write volume or bind mount of every service except the Docker socket,
  anonymous volumes and the mounts in its `backup.skip` label, instead of a fixed list of `/config` and `/scripts`.
  With the new labels that is exactly what it archived before: the apps' `/config`, Recyclarr's `/config` and
  Radarr's `/scripts`, never `/media` or `/incomplete`. A mount inside another mount is archived on its own.
- Archives are named `<service>--<path>.tar.gz` (such as `radarr--config.tar.gz`, was `radarr-config.tar.gz`), and
  the `MANIFEST` is tab-separated with the archive's name in its first column. `scripts/restore.sh` restores what
  the `MANIFEST` lists, and refuses a skipped mount.
- `org.honeybeartech.atlas.backup.exclude` takes comma-separated paths at any depth inside a data mount (it was
  entries directly inside `/config` or `/scripts`, separated by spaces). The apps' `/config/MediaCover` stays as it
  is. A path outside every data mount, or with `..` or a pattern character, still fails the backup and the restore
  before anything stops.
- The smoke test derives its throwaway settings from `.env.example` (every `*_ROOT` and `*_PATH` a temporary
  directory owned by `PUID:PGID` with mode 0755 as on a host, `*_PREFIX`, `*_VOLUME` and `*_NETWORK` names of its
  own, so never the real `SONARR4K_CONFIG_VOLUME`), and checks that skipped mounts and excluded paths are neither
  archived nor overwritten, and that every backup has a `NETWORKS` file. It still never reads `.env` or
  `autoheal.env`.
- The smoke test runs on `ubuntu-24.04` (amd64) instead of `ubuntu-latest`.

### Security

- Every service drops every Linux capability (`cap_drop: [ALL]`) and runs with `no-new-privileges`. The
  linuxserver.io apps add back only `CHOWN`, `DAC_OVERRIDE`, `SETUID`, `SETGID` and `KILL`, which their init needs
  to take ownership of `/config`, start the app as `PUID:PGID` and stop it cleanly; every other service runs with
  none. recyclarr, dozzle and autoheal now have a read-only root filesystem too (socket-proxy already had one;
  recyclarr and dozzle get `/tmp` in memory). The table is in docs/security.md#hardening.
- The policy check enforces it: new rules `no-new-privileges` and `cap-drop`, `cap-add` now fails only on a
  capability outside Docker's default set, and a new rule `devices` refuses host devices mapped into a container.

### Upgrading

- **Backups made before this version can only be restored with the previous release's `scripts/restore.sh`**
  (v0.3.1): check out that tag to restore one. Such a backup has no `VERSION` file; the new `restore.sh` refuses it
  without changing anything. Backups made from now on use the new format.
- Nothing to change in `.env`, and the systemd units are the same as in 0.3.x (they already use the best-effort
  I/O class), so they don't need re-installing.
- Data whose files have unexpected owners can fail with "permission denied" (`EACCES`) after the upgrade: a service
  that runs without capabilities can only reach what it owns. The linuxserver.io apps still take ownership of
  `/config` as they start. Recyclarr runs as `PUID:PGID` with no capabilities, so `RECYCLARR_CONFIG_PATH` must
  belong to that user, as it should already.

## [0.3.1] - 2026-10-13

Two settings the stack needs to take over Atlas as it runs today.

### Upgrading

- **Set `SABNZBD_INCOMPLETE_PATH`** in `.env` (required): the host directory SABnzbd uses as its temporary download
  folder, mounted at `/incomplete`. Point it at wherever SABnzbd assembles downloads now (its *Temporary Download
  Folder* setting).
- **Sonarr 4K moves to port 8988**: point Recyclarr, the indexer manager and anything else using 8888 at 8988. If
  its config volume doesn't follow `CONFIG_VOLUME_PREFIX`, name it with `SONARR4K_CONFIG_VOLUME`.

### Changed

- SABnzbd mounts `SABNZBD_INCOMPLETE_PATH` (a new, required setting) at `/incomplete`, its temporary download folder,
  which can be on another disk or share than `MEDIA_ROOT`.
- Sonarr 4K is published on port 8988 (was 8888), and its config volume can have a name of its own
  (`SONARR4K_CONFIG_VOLUME`, optional; default `<CONFIG_VOLUME_PREFIX>sonarr4k`).

## [0.3.0] - 2026-10-13

Nightly backups copied off the host, Dependabot updates for the linuxserver.io images, and Dozzle as an agent of a
central Dozzle hub.

### Upgrading

- **Dozzle has no web UI on this host any more.** It runs as an agent on port 7007 for a Dozzle hub on another host
  (the hub lists this host as `<address>:7007`). Point anything that linked to port 4040 at the hub instead.
- **Scheduled backups are optional** and need setting up once: a backup server, an SSH key, `backup.env` and the
  systemd units, as [docs/installing.md](docs/installing.md#scheduled-backups) describes. Without them nothing
  changes: `scripts/backup.sh` still works by hand.
- The app images are the same app versions as 0.2.0 (rebuilt base packages only), so no database migrates. Take a
  backup first as usual ([docs/upgrading.md](docs/upgrading.md)); it now stops each app only while its own data is
  copied.

### Added

- Scheduled backups: `scripts/scheduled-backup.sh` takes a backup, copies it to another machine with rsync
  (`SHA256SUMS` last, so a cut-off copy is refused by the restore), keeps the newest 3 here and 30 there, and
  reports to an Uptime Kuma push monitor. Settings in the optional, gitignored `backup.env`
  (`backup.env.example`); systemd user units in `deploy/systemd/` run it nightly at 03:00
  ([docs/installing.md](docs/installing.md#scheduled-backups)).
- A service's `org.honeybeartech.atlas.backup.exclude` label lists entries in its `/config` or `/scripts` that
  backups leave out and restores keep. Radarr, Sonarr (both instances) and Lidarr leave out their posters
  (`/config/MediaCover`), which they download again.

### Changed

- `scripts/backup.sh` stops each service only while its own data is copied, and compresses after it has started
  again (with pigz when it's installed), instead of stopping the whole stack for the whole backup.
- Dozzle runs as an agent (`dozzle agent`, port 7007) for the homelab's Dozzle hub on another host, which shows
  every host's logs in one web UI, and moves to 11.3.2, the hub's version. Atlas no longer has a Dozzle web UI of
  its own on port 4040.
- Radarr and Radarr 4K, Sonarr and Sonarr 4K, Lidarr, SABnzbd and socket-proxy move to linuxserver.io's newest
  builds of the same app versions: rebuilt base packages, no database migration.
- linuxserver.io images are pinned by their `version-<app version>` tag (socket-proxy by its bare version)
  instead of the `-lsNNN` build tag, which Dependabot can't follow. Dependabot now proposes their new versions
  and rebuilds; a rebuild (same tag, new digest, nothing else changed) is merged automatically once the checks
  pass, like patch and minor updates.
- Dependabot checks for updates every Monday at 06:00 UTC.

## [0.2.0] - 2026-10-07

autoheal: a service whose health check fails is restarted automatically, through a socket proxy that can only
list, restart and stop containers.

### Upgrading

- Two new services, `autoheal` and `socket-proxy`, start with the rest (`docker compose up -d`); they need no
  settings. For restart notices, create `autoheal.env` from `autoheal.env.example` (mode `600`) with a webhook
  URL; without it, restarts are only logged.
- Take a backup first as usual ([docs/upgrading.md](docs/upgrading.md)); no app version changes in this release.

### Added

- autoheal restarts any service whose health check fails (every app, Dozzle, Recyclarr and the proxy carry the
  `autoheal: "true"` label), and can post each restart to a webhook such as a Discord channel (`WEBHOOK_URL` in
  the optional, gitignored `autoheal.env`). It reaches Docker only through `socket-proxy`, which allows listing,
  inspecting, restarting and stopping containers and nothing else, on an internal network with no published
  port. Both are labelled policy exceptions (`latest` for autoheal, whose only maintained tag it is;
  `docker-socket` for the proxy).
- The smoke test makes a container unhealthy and checks that autoheal restarts it, and retries the stack's start
  once when a service fails for a network reason (Recyclarr's first fetch from GitHub).
- `scripts/backup.sh` also backs up `autoheal.env`.

### Changed

- The health checks' start period is 10 minutes (was 3), so autoheal can't restart an app in the middle of a
  slow database migration after an upgrade; a healthy app is still reported within seconds.

## [0.1.0] - 2026-10-07

The first release: the Atlas stack as a Compose file, every image pinned by version tag and digest, with the
checks, backups and release signing around it.

### Added

- `compose.yaml` with 10 services: Radarr 6.4.4 and Sonarr 4.0.20 (each with a 4K instance), Lidarr 3.1.0,
  Bazarr 1.6.2 (with a 4K instance), SABnzbd 5.1.3, Recyclarr 8.7.3 and Dozzle 11.3.0. Each app's config
  lives in a Docker volume named `<CONFIG_VOLUME_PREFIX><app>`, so an existing installation's volumes can be
  adopted; media is mounted at `/media` from `MEDIA_ROOT`.
- A health check for every service, so `docker compose ps` and `docker compose up --wait` show a broken app.
  Needs Docker Engine 25 and Compose 2.24 or later.
- `.env.example` listing every setting the stack reads; no secrets go in it.
- `scripts/backup.sh` and `scripts/restore.sh`: back up every service's `/config` and `/scripts` mount and
  `.env` with a manifest and checksums (readable only by the user who ran it), and restore them after
  verifying the checksums and asking first. [docs/rebuilding.md](docs/rebuilding.md) brings the stack back on
  a new host from a backup.
- `scripts/check_compose.py`: the stack's policy check (every image pinned as `name:tag@sha256:<digest>`, no
  `latest`, no build, nothing privileged, no added capabilities, host network or PID namespace, no Docker
  socket mount, a health check on every service, unless a service's `org.honeybeartech.atlas.allow.<rule>`
  label gives the reason), and the CycloneDX SBOM of the images attached to each release.
- CI on every change: ruff, yamllint, shellcheck, actionlint, gitleaks over the whole history, the checker's
  tests (90 % branch-coverage floor), the policy check, and a smoke test that starts the whole stack, waits
  until every service is healthy, then backs it up, changes it, restores it and checks the result. CodeQL,
  OpenSSF Scorecard, dependency review and a DCO check also run.
- Dependabot for the images, the Python tools and the Actions; patch and minor updates merge automatically
  once every required check passes, major updates wait for the maintainer.
- A weekly vulnerability scan of every pinned image (Trivy), reported to code scanning.
- Releases (this one first) carry a source archive, the SBOM, `SHA256SUMS` signed keylessly with cosign, and
  SLSA build provenance ([docs/verifying-releases.md](docs/verifying-releases.md)).
- Project policies (`SECURITY.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`)
  and docs: quick start, installing, upgrading, rebuilding, architecture, interfaces, security requirements,
  assurance case, dependencies and roadmap.

### Security

- Known vulnerabilities at release: 155 open findings from the image scan, all in upstream images with no
  fixed build yet (the .NET runtimes bundled into Radarr, Lidarr and Sonarr; Python packages in SABnzbd and
  Bazarr), none reachable from the internet. Triage and mitigations:
  [docs/dependencies.md](docs/dependencies.md#current-findings).

[Unreleased]: https://github.com/HoneyBearTech/homelab-atlas/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/HoneyBearTech/homelab-atlas/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/HoneyBearTech/homelab-atlas/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/HoneyBearTech/homelab-atlas/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/HoneyBearTech/homelab-atlas/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/HoneyBearTech/homelab-atlas/releases/tag/v0.1.0
