# syntax=docker/dockerfile:1
#
# Firefox 160 (Mozilla's own release build), streamed into a browser tab, for Railway.
#
# Base: linuxserver.io baseimage-selkies, release debiantrixie-60ce2ea6-ls152
# (built 2026-11-16, Debian 13, Selkies 2.2.1, labwc Wayland session). The
# digest is the multi-arch index on ghcr.io. To upgrade, replace tag and
# digest together with a newer "debiantrixie-<hash>-ls<n>" release.
FROM ghcr.io/linuxserver/baseimage-selkies:debiantrixie-60ce2ea6-ls152@sha256:8ec2ec5f81bc444643838fe3eea79f0e2ba09f6afff4b6f5b39f3e7cc05efcd1

# Firefox release from Mozilla's archive, unmodified. Release tarballs stay
# downloadable forever, so every rebuild gets the same bytes (checked
# against Mozilla's SHA256SUMS). To upgrade, take the version from
# https://product-details.mozilla.org/1.0/firefox_versions.json and its
# "linux-x86_64/en-US/firefox-<v>.tar.xz" line from
# https://ftp.mozilla.org/pub/firefox/releases/<v>/SHA256SUMS.
ARG FIREFOX_VERSION=160.0.1
ARG FIREFOX_SHA256=844d8a77aa4672a08ded949b6206f84d91bb82f6637c090fd58c3126e9d44119

# Image defaults for Railway. Variables set on the Railway service win.
#  - PUID/PGID 1000: fixed owner of the /config volume. Do not change them
#    after the first boot, because files already on the volume keep the old ids.
#  - START_DOCKER=false: Railway gives no privileged containers, so the
#    bundled Docker daemon can never run there.
#  - SELKIES_ALLOWED_ORIGINS empty: the base image ships "*", which lets any
#    website open the stream's WebSocket with the browser's cached login.
#    Empty is Selkies' own default: same-origin only.
#  - SELKIES_ENABLE_BASIC_AUTH=false: nginx does the login. Selkies listens
#    on loopback only.
#  - PIXELFLUX_WAYLAND=true: labwc Wayland session, as in linuxserver's
#    own Firefox image.
ENV PUID=1000 \
    PGID=1000 \
    START_DOCKER=false \
    SELKIES_ALLOWED_ORIGINS="" \
    SELKIES_ENABLE_BASIC_AUTH=false \
    PIXELFLUX_WAYLAND=true \
    TITLE="Firefox" \
    CUSTOM_USER=firefox \
    PORT=3000

# Runtime libraries Mozilla's Linux build needs beyond the base image.
# The ldd check (with Firefox's own directory on the library path, as at
# run time) fails the build if a system library Firefox needs is missing.
RUN set -eux; \
  apt-get update; \
  DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    libasound2t64 libdbus-glib-1-2 libpci3 libx11-xcb1 libxcomposite1 \
    libxdamage1 libxrandr2 libxss1 xz-utils; \
  curl -fsSL --retry 5 --retry-all-errors -o /tmp/firefox.tar.xz \
    "https://ftp.mozilla.org/pub/firefox/releases/${FIREFOX_VERSION}/linux-x86_64/en-US/firefox-${FIREFOX_VERSION}.tar.xz"; \
  echo "${FIREFOX_SHA256}  /tmp/firefox.tar.xz" | sha256sum -c -; \
  tar -xJf /tmp/firefox.tar.xz -C /opt; \
  rm -f /tmp/firefox.tar.xz; \
  missing="$(find /opt/firefox -maxdepth 1 -name '*.so' -exec env LD_LIBRARY_PATH=/opt/firefox ldd {} + 2> /dev/null | grep 'not found' | sort -u || true)"; \
  if [ -n "$missing" ]; then echo "missing libraries: $missing" >&2; exit 1; fi; \
  ln -sf /opt/firefox/firefox /usr/bin/firefox; \
  install -D -m 0644 /opt/firefox/browser/chrome/icons/default/default48.png \
    /usr/share/icons/hicolor/48x48/apps/firefox.png; \
  grep -q "^Version=${FIREFOX_VERSION}$" /opt/firefox/application.ini; \
  apt-get clean; \
  rm -rf /var/lib/apt/lists/* /var/tmp/* /tmp/*

COPY policies.json /opt/firefox/distribution/policies.json
COPY autostart /defaults/autostart
COPY autostart /defaults/autostart_wayland
COPY menu.xml /defaults/menu.xml
COPY menu_wayland.xml /defaults/menu_wayland.xml
COPY patch-image.sh /tmp/railway-desktop/patch-image.sh
COPY nginx-origin-map.conf nginx-server-hardening.conf /tmp/railway-desktop/
COPY railway-start.sh /usr/local/bin/railway-start
COPY pkg-restore.sh /usr/local/bin/railway-pkg-restore

# Build-time edits of the image's nginx files. The script checks every
# anchor it edits and fails the build if the upstream files have changed.
RUN bash /tmp/railway-desktop/patch-image.sh \
 && rm -rf /tmp/railway-desktop \
 && chmod 0755 /usr/local/bin/railway-start /usr/local/bin/railway-pkg-restore /defaults/autostart /defaults/autostart_wayland \
 && chmod 0644 /opt/firefox/distribution/policies.json /defaults/menu.xml /defaults/menu_wayland.xml

EXPOSE 3000

# Railway runs its own init (podman-init) as PID 1, and the image's /init
# (s6-overlay) refuses to start unless it is PID 1. railway-start brings up
# the same s6 supervision tree without that check. catatonit (part of the
# linuxserver.io base image) reaps zombies and forwards signals, as a child
# subreaper when it is not PID 1 itself.
ENTRYPOINT ["/usr/bin/catatonit", "--", "/usr/local/bin/railway-start"]
