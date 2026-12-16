# Assurance case

Why homelab-atlas meets its [security requirements](security.md): the threat model, the trust boundaries,
the secure design principles it follows, and how common weaknesses are countered.

## Threat model

| Asset | Threat | Countered by |
| --- | --- | --- |
| The host | A compromised or malicious image | Digest pins; versions change only by reviewed pull request; no privileged, capability, host-namespace or socket access without a reasoned label |
| The host | A container breaking out through the Docker socket | The `docker-socket` rule; only Dozzle and socket-proxy mount it (socket-proxy filters the API for autoheal down to list, inspect, restart and stop, and read the daemon's information), as labelled exceptions with its UI kept on the LAN |
| Container logs, the Docker API | Someone on the LAN connecting their own Dozzle to the Dozzle agent's port | The agent accepts only a peer presenting the homelab's own certificate and key (Docker secrets owned by root, never committed or backed up), never the pair built into every Dozzle image, and doesn't start without them; the smoke test proves both; the port stays on the LAN |
| App API keys and credentials | Committed to the public repository | Kept in the apps' config directories (`CONFIG_ROOT`), never in the repo; `.gitignore`; gitleaks over the history in CI; GitHub push protection |
| App API keys and credentials | Leaked through a backup | `scripts/backup.sh` writes backups readable only by the user who ran it; documented as secret, to be kept off the host; the scheduled copy off the host can be encrypted with age to a key that isn't on the host (`BACKUP_AGE_RECIPIENT`) |
| The media library | A compromised app deleting or encrypting it | Apps run as `PUID:PGID`, not root; storage-level snapshots recommended ([upgrading.md](upgrading.md#backing-up)) |
| The app databases | An upgrade that migrates and breaks them | `scripts/backup.sh` before every upgrade; rollback = a revert (or the old tag) + `scripts/restore.sh`, both exercised by the CI smoke test |
| The app databases | A deploy starting or recreating a service in the middle of a backup or restore | `scripts/backup.sh` and `scripts/restore.sh` hold the pull agent's deploy lock while they run; the agent skips its runs meanwhile |
| The host | A bad change merged to `main` deploying by itself | The required checks (policy check, smoke test) pass before any merge; new major versions of the apps wait for the maintainer, and the nightly backup is behind the updates that merge automatically; the pull agent only fast-forwards and backs out a change that doesn't resolve or pull; rollback is a revert pull request |
| The release | Tampered release files | Keyless-signed `SHA256SUMS`, SLSA provenance, signed tags |
| The CI pipeline | Untrusted pull request input running with credentials | `pull_request` only, read-only token by default, untrusted values only via `env:`, actions pinned by SHA |
| Operator privacy | Hostnames, addresses or paths in the public repo | Placeholders only; reviewed in every pull request |

Attackers considered: a compromised upstream image or registry tag; someone on the LAN reaching an app's
web UI; a malicious pull request; a malicious download. Out of scope: an attacker who already has root or
`docker` group access on the host, or write access to `.env` or the data directories.

## Trust boundaries

1. **Registries → host.** Images are trusted only at the digest a reviewed commit names.
2. **Repository → host.** The maintainer's host runs `main`: a pull agent fetches it and only fast-forwards,
   refusing rewritten history and local changes, so the host never runs code that wasn't merged.
   Nothing connects in to the host to deploy. (Others can run a tagged, signed release instead.)
3. **LAN → apps.** Each web UI is behind the app's own authentication; anything beyond the LAN needs the
   operator's reverse proxy.
4. **Containers → host.** Only the apps' config directories, `MEDIA_ROOT`, Radarr's scripts and Recyclarr's config are
   mounted; no host namespaces. The two socket mounts (Dozzle; socket-proxy, which autoheal reaches only on an internal
   network) are reviewed, labelled exceptions.
5. **Internet → apps.** Indexer results and downloads are untrusted data handled by the apps.
6. **Pull requests → CI.** Fork pull requests get a read-only token and no secrets. The project's one
   secret, a Docker Hub token that can only read public images (once the maintainer adds it), is logged out
   before the smoke test starts any container.

## Secure design principles

- **Least privilege**: unprivileged app users, every capability dropped and only the needed ones added back, no
  new privileges, no host namespaces, read-only CI tokens raised per job.
- **Fail-safe defaults**: the policy check fails on anything it doesn't recognise as allowed; an exception
  needs a reason, in the file, in review.
- **Complete mediation**: every change to what runs passes through a pull request and the same checks;
  the host only fast-forwards to merged commits.
- **Economy of mechanism**: one Compose file, one standard-library checker, upstream images unchanged.
- **Separation of privilege**: secrets live with the apps, settings in `.env`, configuration in git.
- **Open design**: the whole configuration, policy and release process are public.

## Common weaknesses

| Weakness | Where it could arise | How it's countered |
| --- | --- | --- |
| CWE-494 (code downloaded without integrity check) | Image pulls | Digest pins; signed release checksums |
| CWE-798 / CWE-312 (hard-coded or cleartext credentials) | Compose `environment:`, `.env`, docs | No secrets in the repo; gitleaks; push protection |
| CWE-250 (unnecessary privileges) | Container settings | Policy rules `privileged`, `no-new-privileges`, `cap-drop`, `cap-add`, `host-*`, `docker-socket`, `devices`; read-only root filesystems where the images allow it |
| CWE-1104 (unmaintained third-party components) | Images, tools, Actions | Renovate weekly; triage SLAs ([dependencies.md](dependencies.md)) |
| CWE-77/78 (injection) | Workflows | Untrusted values only via `env:`; actionlint with shellcheck; CodeQL for Actions |
| CWE-20 (improper input validation) | The checker's input | It reads JSON only with the standard library, never evaluates it, and exits 2 on anything that isn't a JSON object |

## Evidence

- CI on every change: ruff (with the bandit rules), yamllint, actionlint, gitleaks over the history,
  shellcheck, pytest with a 90 % branch-coverage floor, `docker compose config`, the policy check, and a
  smoke test that starts every pinned image, waits for its health check and checks the scheduled backup's encrypted
  copy off the host (only the archive leaves, the right key opens it, another doesn't): a dynamic test of the stack
  and the scripts.
- A weekly Trivy scan of every pinned image, and on every change to `compose.yaml`, into code scanning.
- CodeQL (Python and Actions) on every pull request and weekly; OpenSSF Scorecard weekly; dependency
  review on every pull request.
