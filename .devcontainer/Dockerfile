# Self-contained dev/CI image for DMG (a Game Boy emulator in EigenScript).
#
# DMG runs .eigs directly against the runtime and has both a headless mode
# (Blargg serial-output tests) and an SDL2 --gfx mode. This image carries a
# full EigenScript source tree at a pinned commit, builds the gfx variant (a
# strict superset of headless — runs the unit tests fine), puts it on PATH, and
# ships SDL2 + Xvfb so a Codespace can run the emulator graphically. CI uses
# the same image for the ROM-free unit tests; the commit fixes the runtime version.
FROM debian:stable-slim

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        git \
        libsdl2-2.0-0 \
        xvfb \
        xauth \
        x11-apps \
        x11-utils \
        xdotool \
        python3 \
        python3-pil \
        time \
 && rm -rf /var/lib/apt/lists/*

# Full EigenScript source at the pinned commit; build the gfx variant (SDL2 is
# dlopen'd, so building needs no -dev headers). stdlib resolves at ../lib.
ARG EIGS_REF=0e2dd23dadf5c7c1d3e9338b481329c6a5216255
RUN git init /opt/eigenscript \
 && git -C /opt/eigenscript fetch --depth 1 https://github.com/InauguralSystems/EigenScript.git "${EIGS_REF}" \
 && git -C /opt/eigenscript checkout --detach FETCH_HEAD \
 && make -C /opt/eigenscript gfx CC=gcc

ENV EIGS_DIR=/opt/eigenscript
ENV PATH="/opt/eigenscript/src:${PATH}"
WORKDIR /workspaces/DMG
