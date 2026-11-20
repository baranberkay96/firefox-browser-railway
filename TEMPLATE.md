# TEMPLATE: Firefox 160 Cloud Browser in Your Browser

Composer spec. `template.json` is the machine-readable copy.

## Service

| Field | Value |
|---|---|
| Name | Browser |
| Source | repo `baranberkay96/firefox-browser-railway`, root `/services/browser` |
| Base | `ghcr.io/linuxserver/baseimage-selkies:debiantrixie-60ce2ea6-ls152@sha256:8ec2ec5f…` (2026-11-16) |
| Firefox | Mozilla release tarball 160.0.1, SHA-256 pinned (checked 2026-11-20) |
| Public domain | yes, target port 3000 |
| Healthcheck | `/healthz` (unauthenticated, proxies Selkies `/api/health`), timeout 600 s |
| Restart | ON_FAILURE, 10 retries |
| Volume | `/config` |

Variables: `PASSWORD` (`secret(32)`), `CUSTOM_USER` (`firefox`), `PORT` (3000), `TZ`, `TITLE`, `FIREFOX_CLI`, `RAILWAY_SHM_SIZE_BYTES` (1 GiB), `APT_PACKAGES`, `RAILWAY_DEPLOYMENT_DRAINING_SECONDS` (15).

## Improvements over market templates

- Mozilla's unmodified release build, pinned by version and SHA-256, instead of `latest` images or PPA rebuilds.
- Login enforced in nginx at build time; an empty, short or overlong password locks the login instead of opening the browser or failing the deploy (STANDARD 8.29).
- Password stored only as a SHA-512 crypt hash and removed from the environment before Firefox starts.
- Origin check and anti-framing headers; Selkies WebSocket same-origin only.
- s6 services started without PID 1 (Railway runs podman-init as PID 1).
- Stale profile locks from the previous container removed at start ("Firefox is already running" after redeploys).
- 1 GiB `/dev/shm`, clean shutdown window on redeploy, package restore after redeploys.

## Resources

| Service | Idle RAM | Typical RAM | CPU |
|---|---|---|---|
| Browser | 0.65 GB (measured, Firefox open, no viewer) | 1–2 GB with several tabs | 0.1 vCPU idle, 1–2 vCPU while streaming video |

Estimated cost: about $5–15/month for occasional use, more for many hours of streaming per day. Minimum plan: Hobby (Trial's 1 GB per service is tight with more than a few tabs).

## Verification checklist

- `/healthz` returns 200; `/` without login returns 401; `/` with the generated login returns 200.
- After login, the stream shows Firefox; open a web page.
- Redeploy: the profile (a bookmark) survives and Firefox opens without "already running".
- A short `PASSWORD` (e.g. `abc`) keeps the deploy healthy and locks the login.

## Open questions

- Firefox content sandbox without user namespaces runs at a reduced level; acceptable for a single-user remote browser.
