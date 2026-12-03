# syntax=docker/dockerfile:1
# Build a new image from the pinned official OpenBot 0.82.0 image. Author: TheWalkingGlitch.
# The build replaces app.asar in that new image. It does not change a running container.
FROM node:22-bookworm-slim AS patch
COPY patch-openbot-0.82.mjs /tmp/patch-openbot-0.82.mjs
COPY --from=ghcr.io/nightly-labs/openbot:0.82.0@sha256:3426c43c1effb7058a262f4dbb099ad2ccc1148454df2cb0494158915703994c /opt/OpenBot/app/resources/app.asar /tmp/app.asar
RUN node /tmp/patch-openbot-0.82.mjs /tmp/app.asar

FROM ghcr.io/nightly-labs/openbot:0.82.0@sha256:3426c43c1effb7058a262f4dbb099ad2ccc1148454df2cb0494158915703994c
USER root
COPY --from=patch --chown=root:root /tmp/app.asar /opt/OpenBot/app/resources/app.asar
USER openbot
