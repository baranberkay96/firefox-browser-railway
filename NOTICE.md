# NOTICE: Firefox Cloud Browser template

This is a community template. It is not made, endorsed or supported by Mozilla. Firefox and the Firefox logo are trademarks of the Mozilla Foundation in the U.S. and other countries; they are used here only to name the unmodified browser the template installs.

## Firefox

| Item | Value |
|---|---|
| Build | Mozilla's official release `firefox-160.0.1.tar.xz` (linux-x86_64, en-US) |
| Source | https://ftp.mozilla.org/pub/firefox/releases/160.0.1/linux-x86_64/en-US/firefox-160.0.1.tar.xz |
| Integrity | SHA-256 `844d8a77aa4672a08ded949b6206f84d91bb82f6637c090fd58c3126e9d44119`, from Mozilla's `SHA256SUMS` for that release, checked at build time |
| License | Mozilla Public License 2.0, with third-party components under their own licenses (`about:license` in the browser) |
| Changes | None to the program files. The template adds `distribution/policies.json`, Firefox's documented enterprise-policy file, which turns off the built-in updater, telemetry and the first-run and default-browser prompts |

The binary is downloaded from Mozilla at build time and is not stored in this repository.

## Base image and its components

The service is built `FROM ghcr.io/linuxserver/baseimage-selkies:debiantrixie-60ce2ea6-ls152@sha256:8ec2ec5f81bc444643838fe3eea79f0e2ba09f6afff4b6f5b39f3e7cc05efcd1` (built 2026-11-16). This repository contains no copy of its source files.

| Component | Source | License | How it is used |
|---|---|---|---|
| linuxserver.io baseimage-selkies, release `debiantrixie-60ce2ea6-ls152` | https://github.com/linuxserver/docker-baseimage-selkies | GPL-3.0 | Base image (`FROM`): s6 service definitions, `init-nginx`, `/defaults/default.conf`, the labwc Wayland session |
| Selkies 2.2.1 | https://github.com/selkies-project/selkies | MPL-2.0 | Streaming server and web client, in the base image |
| s6-overlay | https://github.com/just-containers/s6-overlay, https://skarnet.org/software/ | ISC | Process supervision. `railway-start` calls `s6-svscan`, `s6-rc-compile`, `s6-rc-init` and `s6-rc` from the image |
| catatonit | https://github.com/openSUSE/catatonit (Debian package in the base image) | GPL-2.0-or-later | Container init and subreaper (`ENTRYPOINT`) |
| Debian 13 packages (labwc, foot, nginx, PulseAudio, Mesa, GTK and the Firefox runtime libraries installed by the Dockerfile) | https://packages.debian.org/trixie/ | Each package's own license (`/usr/share/doc/*/copyright` in the image) | In the base image or installed with apt |

### GPL notes

- The GPL parts of the base image stay under their licenses. Their complete corresponding source is published by their authors at the repositories above, at the git revision named in the image label.
- **Modified files:** at build time, `services/browser/patch-image.sh` edits `/defaults/default.conf` (GPL-3.0, from docker-baseimage-selkies: basic auth switched on, an Origin check, anti-framing headers and a `/healthz` location) and `/etc/nginx/nginx.conf` (2 worker processes, error log on stderr). The script and the inserted snippets (`nginx-origin-map.conf`, `nginx-server-hardening.conf`) are the complete record of these changes.
- The template replaces `/defaults/autostart`, `/defaults/autostart_wayland`, `/defaults/menu.xml` and `/defaults/menu_wayland.xml` with its own short files that start Firefox. They follow the layout of linuxserver.io's `docker-firefox` (GPL-3.0); no file of that repository was copied.
- The files written for this template (`Dockerfile`, `railway-start.sh`, `pkg-restore.sh`, `patch-image.sh`, the nginx snippets, the autostart and menu files, `policies.json` and the documentation) are offered under GPL-3.0-or-later. `railway-start.sh`, `pkg-restore.sh`, `patch-image.sh` and the nginx snippets come from our own Chromium Cloud Browser template.

## Upstream files checked

- `Dockerfile`, `root/defaults/default.conf` and `root/defaults/startwm_wayland.sh` of docker-baseimage-selkies at tag `debiantrixie-60ce2ea6-ls152`. Every anchor `patch-image.sh` edits is present there.
- `Dockerfile` and `root/defaults/*` of linuxserver/docker-firefox at release `1160.0.1build1-1xtradeb1.2404.1-ls138` (for the autostart layout and the Firefox preferences it sets). That image installs a third-party PPA rebuild of Firefox; this template uses Mozilla's own build instead.
- https://product-details.mozilla.org/1.0/firefox_versions.json on 2026-11-20 (latest release 160.0.1).

## Market templates

Three Firefox templates on the Railway marketplace were reviewed for features only (jlesage/firefox with a VNC password, and two Selkies-based images). No files or text were copied.

## Railway Fair Use

Use this browser for your own browsing and for testing websites. Railway's Fair Use Policy forbids proxies, VPNs, anonymization services, scraping that violates websites' terms, abusive bots, cryptocurrency mining and reselling compute.
