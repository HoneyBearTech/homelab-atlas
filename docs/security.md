# Security requirements

What homelab-atlas is meant to guarantee, what it leaves to the operator and the apps, and where secrets
live. The reasoning behind these requirements is in the [assurance case](assurance-case.md).

## What homelab-atlas protects

1. **Only reviewed versions run.** Every image is pinned as `name:tag@sha256:<digest>`. A registry tag
   that is moved or hijacked doesn't change what `docker compose pull` fetches; a new version arrives only
   as a pull request that changes the digest.
2. **No container gets more of the host than it needs.** Every service drops every Linux capability, adds back
   only the ones its image needs (never more than Docker's default set) and can't gain privileges from setuid
   binaries or file capabilities. No service runs privileged, shares the host's network or PID namespace, maps a
   host device or mounts the Docker socket (which is root on the host), unless the exception is written into the
   service as a reasoned label and reviewed. Where an image allows it, its root filesystem is read-only
   ([Hardening](#hardening)).
3. **No secrets in the repository.** The apps keep their API keys, logins and provider credentials in
   their own config directories (under `CONFIG_ROOT`), outside the repository. `.env` holds settings only; the
   secrets a service can only read from its environment, autoheal's optional webhook URL and Seerr's optional
   database password, are in `autoheal.env` and `seerr.env`. All are gitignored. Secret
   scanning with push protection and a gitleaks scan of the whole history in CI back this up.
4. **No host details in the repository.** It is public: no hostnames, IP addresses, internal domains or
   host paths are committed. Examples use placeholders.
5. **Releases are verifiable.** Release files are listed in a `SHA256SUMS` signed keylessly by the release
   workflow, with SLSA provenance and an SBOM of the pinned images ([verifying-releases.md](verifying-releases.md)).

## Policy

`scripts/check_compose.py` enforces requirements 1 and 2 on the resolved Compose file in CI and before
every release. A service may break a rule only with the label `org.honeybeartech.atlas.allow.<rule>` and a
non-empty reason:

| Rule | Fails when a service |
| --- | --- |
| `image` | has no `image` |
| `digest` | uses an image without both a tag and a `sha256` digest |
| `latest` | uses the `latest` tag |
| `build` | builds an image instead of pulling a pinned one |
| `privileged` | sets `privileged: true` |
| `no-new-privileges` | doesn't set `security_opt: [no-new-privileges:true]` |
| `cap-drop` | doesn't drop every capability (`cap_drop: [ALL]`) |
| `cap-add` | adds a capability outside Docker's default set (adding back one of those only narrows the default) |
| `host-network` / `host-pid` | uses the host's network or PID namespace |
| `docker-socket` | mounts the Docker socket |
| `devices` | maps a host device into the container (a GPU reservation under `deploy.resources` is allowed) |
| `healthcheck` | has no health check, or disables it (one defined only in the image isn't visible to the check) |

## Hardening

What each service runs with, beyond the policy. Every service has `cap_drop: [ALL]` and
`no-new-privileges:true`, and every service whose image allows it has a read-only root filesystem. The smoke test
proves each one still starts healthy with data directories owned by `PUID:PGID` as on a host, survives a backup and
restore, and that autoheal can still restart a container through socket-proxy with these settings. It runs once
with every optional profile on and once with the core services only; the policy check covers every profile.

| Service | Capabilities added back | Read-only root filesystem | Why |
| --- | --- | --- | --- |
| radarr, radarr4k, sonarr, sonarr4k, lidarr, bazarr, bazarr4k, sabnzbd | `CHOWN`, `DAC_OVERRIDE`, `SETUID`, `SETGID`, `KILL` | no, tried again (see below) | The linuxserver.io init (s6) runs as root: it takes ownership of `/config` and the app's own directories for `PUID:PGID` (`CHOWN`; it must enter directories it doesn't own to do so, `DAC_OVERRIDE`), starts the app as that user (`SETUID`, `SETGID`) and signals it to stop (`KILL`; without it every stop waits for Docker's timeout and kills the app). Their root stays writable: s6-overlay runs its init from `/run`, which a tmpfs mounts without exec, and the init rewrites `/etc/passwd` for `PUID` |
| recyclarr | none | yes (`/tmp` in memory) | Runs as `PUID:PGID` and writes only its config directory and `/tmp`. Its API and web page (port 7982, with an API key) and its health and metrics port (7983, without one) aren't published: only the stack's own network reaches them |
| seerr | none | yes (`/tmp` in memory) | Runs as `PUID:PGID` (Node under `init`) and writes only its config directory |
| dozzle | none | yes (`/tmp`, `/data` in memory) | Reads the Docker socket and its certificate and key, all owned by root; writes only its address file to `/tmp` and the notification settings the Dozzle hub sends it to `/data`. The hub keeps those settings and sends them again each time it starts (an agent restarted while the hub runs has none until then) |
| autoheal | none | yes | Only talks to socket-proxy; runs as `65534:65534` (nobody) |
| socket-proxy | none | yes (`/run`, `/tmp` in memory) | Only reads the socket |

Read-only for the linuxserver.io apps was tried again with the images pinned here (`read_only: true` and
`tmpfs: [/run:exec]` on every one of them, in the smoke test). Their documentation says each image "can be run with a
read-only container filesystem" (radarr, sonarr, lidarr, bazarr, sabnzbd), on a reasonable-endeavours basis, and
[Running Containers Read-Only](https://docs.linuxserver.io/misc/read-only/) lists what it costs: `/run` must be a
tmpfs with `exec`; `PUID` and `PGID` have no effect (the app runs as UID 911 and its permissions are applied to the
`/config` mount); `UMASK` has no effect; Docker mods and custom services don't run; custom scripts are limited; and
an app that writes to its working directory can't run read-only. None of the five needs another tmpfs. They all
started healthy, with a banner saying exactly that, but they ran as UID 911 instead of `PUID`, so `/config` would be
re-owned on a real host and `PUID:PGID` and `UMASK` (set in `.env`, and what lets the apps and the operator share
`/media`) would stop applying. No app was switched: they stay writable until the image can run
read-only as the configured user, which is also what the roadmap line waits for. socket-proxy already runs
read-only (its documentation lists the same `/run` tmpfs).

Each capability was found by starting the image without it: the app then fails to start, can't write its
database, can't repair a `/config` with files owned by another user, or takes 30 seconds to stop and is killed.
Without `CHOWN` and `DAC_OVERRIDE` the apps' root can only reach what it owns.

### Why this autoheal

The Docker health check only marks a container unhealthy; something has to restart it. Three tools were compared
(November 2026):

| | `willfarrell/autoheal` (replaced) | `tmknight/docker-autoheal` (chosen) | `qmcgaw/deunhealth` |
| --- | --- | --- | --- |
| Base | Alpine 3.18, end of life; upstream pins it and hasn't committed since September 2025 | Alpine 3.24, Rust, versioned tags (0.14.1, 5 November 2026) | Go, no release since 2021 |
| Needs from the Docker API | list, inspect, restart, stop | list, inspect, restart, stop and `GET /info` once at start | the events API, which the proxy doesn't pass on |
| Webhook, stop timeout | yes | yes | neither |
| Tag | only `latest` is maintained (policy exception) | pinned tag and digest, no exception | n/a |
| Licence | MIT | GPL-3.0 (run unmodified) | MIT |

`tmknight/docker-autoheal` was proven end to end behind this stack's socket proxy, read-only, hardened and as a
non-root user: it restarted only the labelled unhealthy container and posted the Discord-style webhook.
`deunhealth` was rejected for the missing events API, webhook and stop timeout. Both autoheal tools have one
maintainer. The one added call is `GET /info` (`INFO: 1` on the proxy): read-only, but it reveals host details (kernel, OS, the daemon's proxy settings and plugins), not container environments.

## What it doesn't protect

- **The apps themselves.** A vulnerability in Radarr, Sonarr or another app is that project's to fix;
  homelab-atlas ships the fixed version once it's released ([dependencies.md](dependencies.md)).
- **Access to the web UIs.** Each app has its own authentication, which the operator must turn on
  ([installing.md](installing.md#running-it-securely)). homelab-atlas doesn't add a reverse proxy, TLS or
  single sign-on.
- **The host.** Anyone with root, `docker` group membership or write access to `.env`, `autoheal.env`,
  `seerr.env`, `CONFIG_ROOT`, `SABNZBD_INCOMPLETE_PATH` or `MEDIA_ROOT` controls the stack; those are trusted.
- **Media and downloads.** What the apps download is untrusted content from the internet; the apps run as
  an unprivileged user with access to `/media`, which limits but doesn't remove that risk.
- **Dozzle's access to Docker.** The Dozzle agent needs the Docker socket to read logs; read-only mounting
  doesn't limit the Docker API, so any Dozzle that the agent accepts, and anyone who can use that Dozzle's web UI,
  can see every container's logs. The agent accepts only a Dozzle that presents its own certificate and key, never
  the pair built into every Dozzle image ([installing.md](installing.md#dozzles-certificate)), so whoever holds the
  key (root on the hub's host and on every agent's, and the password manager it is kept in) is trusted too. It is an allowed exception (label
  in `compose.yaml`); keep its port on the LAN.
- **autoheal's reach.** autoheal never holds the socket: `socket-proxy` does (the second allowed exception) and
  passes on only listing, inspecting, restarting and stopping containers and `GET /info` (read-only daemon
  information that reveals host details (kernel, OS, daemon settings, plugins) but no container environment, which autoheal reads once at start and can't run without), on an internal network with no
  published port. Whoever controls autoheal or the proxy can still stop any container on the host and read
  containers' settings, including their environment; this stack keeps no secrets in environment variables.
- **Restart loops.** autoheal restarts an unhealthy app every few minutes for as long as it stays unhealthy;
  that keeps a hung app available but can hide a real fault. Restarts are logged (and sent to the webhook if one
  is set).
- **The age private key.** With `BACKUP_AGE_RECIPIENT` set, the copy off the host is encrypted to an age key whose
  private half isn't on this host, so the backup server holds nothing it can read; but whoever has the key can read
  every backup copied off the host, and whoever loses it can read none. Keeping it is the operator's job. The
  backups in `BACKUP_DIR` on the host aren't encrypted.
- **Upstream images' internals.** linuxserver.io images start as root and drop to `PUID:PGID`; that is the
  image's design and is accepted.

## Where secrets live

| Secret | Where | Never in |
| --- | --- | --- |
| App API keys, UI logins | each app's config directory (`CONFIG_ROOT/<app>/config`) | the repository, `.env`, issues, logs you paste |
| Usenet provider and indexer credentials | SABnzbd's and the apps' config directories | same |
| Radarr and Sonarr API keys for Recyclarr | `CONFIG_ROOT/recyclarr/config` (`recyclarr.yml` or its secrets file) | same |
| Recyclarr's own API key (it can start syncs and change its instances) | `CONFIG_ROOT/recyclarr/secrets/api_key` (`PUID`, mode `400`) | same, and the stack's backups |
| Seerr's API key (it acts as Seerr's admin: there is no read-only key), its Plex token, and the Radarr and Sonarr API keys it uses | `CONFIG_ROOT/seerr/config` (`settings.json`) | same |
| autoheal's webhook URL | `autoheal.env` (mode `600`, gitignored) | same |
| Seerr's PostgreSQL password (when its database is on a server) | `seerr.env` (mode `600`, gitignored); readable with `docker inspect` by root and the `docker` group | same |
| The Dozzle agent's key, shared with the Dozzle hub | `CONFIG_ROOT/dozzle/certs/dozzle_key.pem` (root, mode `600`) and a password manager | same, and the stack's backups |
| The backup's push-monitor URL | `backup.env` (mode `600`, gitignored) | same |
| The backup server's SSH key | `~/.ssh/` on the host, used only for the backup user (`restrict,from=` on the server) | the repository, `.env` |
| The age private key for the backups (`BACKUP_AGE_RECIPIENT`) | off this host, with the operator's recovery secrets | this host, the backup server, anywhere public |
| Backups of the config directories | on the host and off it mode `600`; off the host encrypted with age when `BACKUP_AGE_RECIPIENT` is set | anywhere public |
