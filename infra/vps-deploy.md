# VPS and deploy

- One VPS shared by all apps, behind Cloudflare (TLS) and nginx. This repo is public, so **server IPs and SSH users are not recorded here**; see the `VPS_HOST` and `VPS_USERNAME` GitHub Secrets of each app repo.
- Per app: GitHub Actions builds Docker images, pushes them to GHCR, SSHes into the VPS, runs `docker compose pull`, then `doppler run -- docker compose up -d`. The SSH host, user and key come from Doppler (`${shared.prd.VPS_*}`), not GitHub Secrets; GHCR uses the job's `GITHUB_TOKEN`.
- Pushing to an app repo's `main` = deploying to production.

| App | Directory on the VPS | Notes |
| --- | --- | --- |
| Event Manager | `/opt/event-manager` | Reads secrets from Doppler |
| Journei | `/opt/journei` | Reads secrets from Doppler (since 2026-10-24) |
| News | `/opt/news` | Reads secrets from Doppler; frontend on host port 8082 (since 2026-10-25) |
| Bill Splitter | `/opt/bill-splitter` | Reads secrets from Doppler; frontend on host port 8083 (since 2026-10-25) |
| Shared MongoDB | `/opt/ecosystem-mongo` | Repo `ecosystem-infra`; Doppler `ecosystem-infra/prd` (since 2026-10-25) |
| core-users | `/opt/core-users` | Repo `ecosystem-infra`; `core.dantepham.site`, host port 8084 (DAN-91) |
| Homepage | `/opt/home` | Repo `ecosystem-infra` (`home/`); `dantepham.site` (`www` redirects), host port 8085; its deploy also writes the host nginx block `home.conf` (2026-11-12) |

- MongoDB: one shared instance, `ecosystem-mongo` in `/opt/ecosystem-mongo` (repo `ecosystem-infra`, DAN-90). App stacks join its `ecosystem` network, so it must be deployed before them. See [mongo.md](mongo.md).
- Journei: the `Cross-Origin-Opener-Policy: same-origin-allow-popups` header must match in `frontend/vite.config.ts`, `frontend/nginx.conf` and `nginx/nginx.conf`. New backend variables must be added to `environment:` in `docker-compose.yml`.

## Disk full

The VPS root disk is 20 GB. When it fills, Mongo stops and every app fails; a stopped container drops out of Docker DNS, so apps report `getaddrinfo ENOTFOUND ecosystem-mongo`. Seen on 2026-12-21.

- Check: `df -h /`, `docker system df`, `du -xh / --max-depth=3 | sort -h | tail`. Big container logs are `/var/lib/docker/containers/*/*-json.log`.
- Safe cleanup: `truncate -s 0` on an oversized container log, `journalctl --vacuum-size=200M`, `docker image prune -a -f`, `docker builder prune -a -f`.
- Never run `docker volume prune` or `docker system prune --volumes`: the Mongo data lives in a volume.
- Then `docker restart ecosystem-mongo` (`docker compose up -d` does not restart a container that is still running but stuck) and check each app.
- Every service caps its Docker logs (`logging: json-file`, `max-size: 10m`, `max-file: 3`); add that block to any new service.

## Security

VPS hardening (DAN-5, done 2026-12-21). This repo is public, so no IPs, users or passwords here.

- Root password: rotated.
- SSH: key login set up, and **password login kept on purpose** (decision 2026-12-21). Do not switch to key-only without asking Dang. Password login is set in `/etc/ssh/sshd_config.d/50-cloud-init.conf`, which overrides `sshd_config`.
- fail2ban for sshd: installed (2026-12-21).
- Firewall: ufw denies incoming except 22 (SSH) and 80 (HTTP), IPv4 and IPv6 (2026-12-21). A new public port needs `ufw allow`; host ports for apps stay on `127.0.0.1`.
- iperf3 (a network speed-test server that was public on 5201) removed (2026-12-21).
- Still open (DAN-21, optional): allow HTTP only from Cloudflare's IP ranges.
- Every app's host port (8080-8085) binds to `127.0.0.1`; only the host nginx listens publicly.
