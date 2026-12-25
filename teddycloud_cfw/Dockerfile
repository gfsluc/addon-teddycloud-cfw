ARG BUILD_FROM=ghcr.io/hassio-addons/ubuntu-base/amd64:12.0.1
# hadolint ignore=DL3006
FROM ${BUILD_FROM} AS buildenv

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Setup base
ARG BUILD_ARCH=amd64
ARG TEDDYCLOUD_VERSION="tc_v0.7.1-cfw.11"

# Install build dependencies (unpinned so local HAOS builds remain resilient to Ubuntu updates)
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
         gcc \
         protobuf-c-compiler \
         build-essential \
         git \
         curl \
         ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /buildenv
RUN git clone --depth 1 --branch "${TEDDYCLOUD_VERSION}" https://github.com/Oaradla/teddycloud_cfw /buildenv \
    && git submodule update --init --depth 1 \
         cJSON \
         cyclone/common \
         cyclone/cyclone_tcp \
         cyclone/cyclone_ssl \
         cyclone/cyclone_crypto \
         opus \
         ogg \
         teddycloud_web \
    && make -j"$(nproc)" preinstall NO_SANITIZERS=2 \
    && { curl -fsSL https://raw.githubusercontent.com/toniebox-reverse-engineering/tonies-json/release/tonies.json -o /buildenv/install/pre/config/tonies.json || true; } \
    && { curl -fsSL https://raw.githubusercontent.com/toniebox-reverse-engineering/tonies-json/release/tonieboxes.json -o /buildenv/install/pre/config/tonieboxes.json || true; }

# hadolint ignore=DL3006
FROM ${BUILD_FROM}

EXPOSE 80 443 8443

# Copy built TeddyCloud CFW files (includes contrib/data/www/cfw/ event notice audio files)
COPY --from=buildenv /buildenv/install/pre/data/www/ /teddycloud/data/www/
COPY --from=buildenv /buildenv/install/pre/config/ /usr/share/teddycloud/config/
COPY --from=buildenv /buildenv/install/pre/*.sh /usr/local/bin/
COPY --from=buildenv /buildenv/install/pre/teddycloud /usr/local/bin/teddycloud

# Install runtime dependencies
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
         libubsan1 \
         ffmpeg \
         curl \
         ca-certificates \
         nginx \
    && rm -rf /var/lib/apt/lists/* \
    && update-ca-certificates \
    && mkdir -p /teddycloud/data/ /teddycloud/data/www/ \
    && rm -rf /teddycloud/data/www/custom_img /teddycloud/data/www/plugins \
    && ln -s /data/teddycloud/content /teddycloud/data/content \
    && ln -s /data/teddycloud/library /teddycloud/data/library \
    && ln -s /data/teddycloud/custom_img /teddycloud/data/www/custom_img \
    && ln -s /data/teddycloud/plugins /teddycloud/data/www/plugins \
    && ln -s /data/teddycloud/firmware /teddycloud/data/firmware \
    && ln -s /data/teddycloud/cache /teddycloud/data/cache \
    && ln -s /config/teddycloud/certs /teddycloud/certs \
    && ln -s /config/teddycloud/config /teddycloud/config

# Copy root filesystem
COPY rootfs /
RUN chmod a+x /etc/s6-overlay/s6-rc.d/*/run /etc/s6-overlay/s6-rc.d/*/finish

# Report container health from the web UI so the Supervisor watchdog can restart a hung TeddyCloud
HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD curl -fsS -o /dev/null http://127.0.0.1:80/web/ || exit 1

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

# Labels
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version="${BUILD_VERSION}" \
    maintainer="TeddyCloud CFW Add-on (based on mrueg/addon-teddycloud)" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Community" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://github.com/Oaradla/teddycloud_cfw" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/Oaradla/teddycloud_cfw/blob/cfw/README.md" \
    org.opencontainers.image.created="${BUILD_DATE}" \
    org.opencontainers.image.revision="${BUILD_REF}" \
    org.opencontainers.image.version="${BUILD_VERSION}"
