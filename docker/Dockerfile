ARG DEBIAN_IMAGE=debian:12-slim

FROM ${DEBIAN_IMAGE} AS assets

ARG ARRIBA_VERSION=2.5.1
ARG ARRIBA_TAG=v2.5.1
ARG ARRIBA_COMMIT=02bfd7d359130f653bbdad8563bcf3d03ee4b029
ARG ARRIBA_ASSET=arriba_v2.5.1.tar.gz
ARG ARRIBA_ASSET_SHA256=dcc035bc934ceefa68c6f7a4c50399e0def4c323e4f90462366d68c66b029194

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    test "$(dpkg --print-architecture)" = amd64; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            gzip \
            tar; then \
        break; \
      fi; \
      if [ "$attempt" = 6 ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    asset_url="https://github.com/suhrig/arriba/releases/download/${ARRIBA_TAG}/${ARRIBA_ASSET}"; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      -o "/tmp/${ARRIBA_ASSET}" "$asset_url"; \
    echo "${ARRIBA_ASSET_SHA256}  /tmp/${ARRIBA_ASSET}" | sha256sum -c -; \
    mkdir -p /opt/arriba/share/provenance; \
    tar -xzf "/tmp/${ARRIBA_ASSET}" -C /opt/arriba --strip-components=1 \
      --exclude='arriba_v2.5.1/.git'; \
    test -x /opt/arriba/arriba; \
    test -x /opt/arriba/run_arriba.sh; \
    test -x /opt/arriba/draw_fusions.R; \
    test -s /opt/arriba/database/blacklist_hg38_GRCh38_v2.5.1.tsv.gz; \
    test -s /opt/arriba/database/blacklist_mm39_GRCm39_v2.5.1.tsv.gz; \
    test ! -e /opt/arriba/.git; \
    printf '%s\n' \
      "upstream_repo=https://github.com/suhrig/arriba" \
      "upstream_tag=${ARRIBA_TAG}" \
      "upstream_commit=${ARRIBA_COMMIT}" \
      "upstream_version=${ARRIBA_VERSION}" \
      "release_asset=${asset_url}" \
      "release_asset_sha256=${ARRIBA_ASSET_SHA256}" \
      "release_binary_sha256=$(sha256sum /opt/arriba/arriba | awk '{print $1}')" \
      "native_platform=linux/amd64" \
      "scope=official release binary, bundled databases, documentation, tests, drawing script, and utility scripts" \
      "gui_boundary=draw_fusions.R writes a static PDF; IGV is an external third-party desktop viewer and is not bundled" \
      "pruned=embedded .git history plus runtime-unneeded system headers and static-link objects pulled in by packaged R dependencies" \
      > /opt/arriba/share/provenance/source.txt; \
    rm -f "/tmp/${ARRIBA_ASSET}"

FROM ${DEBIAN_IMAGE}

LABEL org.opencontainers.image.title="arriba" \
      org.opencontainers.image.description="TAFFISH wrapper for Arriba gene-fusion detection" \
      org.opencontainers.image.source="https://github.com/suhrig/arriba" \
      org.opencontainers.image.version="2.5.1" \
      org.opencontainers.image.licenses="MIT AND GPL-3.0-only"

ARG ARRIBA_VERSION=2.5.1
ARG ARRIBA_COMMIT=02bfd7d359130f653bbdad8563bcf3d03ee4b029
ARG ARRIBA_ASSET_SHA256=dcc035bc934ceefa68c6f7a4c50399e0def4c323e4f90462366d68c66b029194

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    test "$(dpkg --print-architecture)" = amd64; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bzip2 \
            ca-certificates \
            coreutils \
            curl \
            gawk \
            grep \
            gzip \
            libstdc++6 \
            libxml2 \
            mawk \
            r-base-core \
            r-bioc-genomicalignments \
            r-bioc-genomicranges \
            r-cran-circlize \
            rna-star \
            samtools \
            sed \
            tar \
            wget \
            xz-utils; then \
        break; \
      fi; \
      if [ "$attempt" = 6 ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /usr/include /usr/lib/gcc; \
    find /usr/lib -type f \( -name '*.a' -o -name '*.o' \) -delete; \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*

COPY --from=assets /opt/arriba /opt/arriba
COPY docker/arriba-smoke /usr/local/bin/arriba-smoke
COPY docker/testdata /opt/arriba/share/testdata

ENV PATH=/opt/arriba:/opt/arriba/scripts:${PATH} \
    TAFFISH_ENV=TAFFISH \
    TAFFISH_NAME=arriba \
    TAFFISH_VERSION=${ARRIBA_VERSION} \
    TAFFISH_RELEASE=1

RUN set -eux; \
    chmod 0755 /usr/local/bin/arriba-smoke; \
    find /opt/arriba -maxdepth 2 -type f \( -name '*.sh' -o -name '*.R' \) -exec chmod 0755 {} +; \
    dpkg-query -W -f='${Package}\t${Version}\t${Installed-Size}\n' \
      > /opt/arriba/share/provenance/debian-packages.tsv; \
    grep -Fx "upstream_commit=${ARRIBA_COMMIT}" /opt/arriba/share/provenance/source.txt >/dev/null; \
    grep -Fx "release_asset_sha256=${ARRIBA_ASSET_SHA256}" /opt/arriba/share/provenance/source.txt >/dev/null; \
    arriba-smoke identity; \
    arriba-smoke core

WORKDIR /work
