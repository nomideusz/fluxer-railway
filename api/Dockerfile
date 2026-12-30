# Fluxer's API image with a patched Node.js. Its own Node 26.10.0 has CVE-2026-143945 (remote code
# execution through JSON.parse, no sign-in needed), fixed in 26.15.1. Upstream's fixed images belong
# to its new single-container setup, which this template does not use yet. api and worker both run this.
FROM node:26.15.1-trixie-slim AS node
FROM ghcr.io/fluxerapp/fluxer-api:2026.1004.160619
COPY --from=node /usr/local/bin/node /usr/local/bin/node
ENV NODE_VERSION=26.15.1
