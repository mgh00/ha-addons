# Claude Terminal: upstream "Advanced SSH & Web Terminal" with the extra
# packages Claude Code needs baked in, so nothing is installed at startup.
#
# Dependabot bumps this tag when upstream releases; CI derives the add-on
# version from it ("<upstream>-<build number>").
FROM ghcr.io/hassio-addons/ssh/amd64:24.2.1

# Unpinned on purpose: every CI build pulls the newest patched versions
# from the base image's Alpine branch.
# hadolint ignore=DL3018
RUN apk add --no-cache \
        chromium \
        chromium-chromedriver \
        font-noto \
        font-noto-emoji \
        github-cli \
        libgcc \
        libstdc++ \
        ripgrep \
        tmux \
        xvfb

ARG BUILD_VERSION=dev
LABEL \
    io.hass.name="Claude Terminal" \
    io.hass.description="Advanced SSH & Web Terminal with Claude Code tooling preinstalled" \
    io.hass.arch="amd64" \
    io.hass.type="addon" \
    io.hass.version="${BUILD_VERSION}" \
    org.opencontainers.image.source="https://github.com/mgh00/ha-addons"
