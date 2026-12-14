FROM amazonlinux:2

LABEL maintainer="Mr. Chu"

ARG TARGETARCH

# 8.0 is the last MongoDB series that ships an Amazon Linux 2 (amazon2) package.
ARG MONGO_BUILD_VERSION=8.0

# Optional exact version, e.g. 8.0.38. Leave empty to resolve the latest patch release.
ARG MONGO_VERSION=""

ENV GOSU_VERSION=1.20 \
    MONGOSH_VERSION=2.14.3

COPY run.sh /usr/local/bin/docker-entrypoint.sh
COPY check.sh /usr/local/bin/docker-healthcheck.sh

# MongoDB no longer serves "-latest" archives, so the exact patch version is
# resolved from the download API first, with pinned fallbacks for every series.
# Newer 8.0 patch releases (8.0.40+) no longer publish amazon2 archives, so an
# auto-resolved version is only used when its tarball actually exists.
# MONGODB_VERSION must not share the ARG name, otherwise the build frontend
# replaces ${MONGO_VERSION} with the ARG value before the shell ever runs.
RUN set -euxo pipefail && \
    ARCHITECTURE= && \
    if [ "$TARGETARCH" = "amd64" ] ; then ARCHITECTURE="x86_64" ; else ARCHITECTURE="aarch64" ; fi && \
    MONGODB_VERSION="${MONGO_VERSION}" && \
    AUTO_VERSION=0 && \
    if [ -z "${MONGODB_VERSION}" ]; then \
      AUTO_VERSION=1; \
      MONGODB_VERSION="$(curl -fsSL https://downloads.mongodb.org/current.json | grep -oE '"version": *"[0-9]+\.[0-9]+\.[0-9]+"' | grep -oE '[0-9]+\.[0-9]+\.[0-9]+' | grep "^${MONGO_BUILD_VERSION}\." | sort -V | tail -n 1)" || MONGODB_VERSION=""; \
    fi; \
    if [ "${AUTO_VERSION}" = "1" ] && [ -n "${MONGODB_VERSION}" ] && \
       [ "$(curl -sS -o /dev/null -w '%{http_code}' -I "https://fastdl.mongodb.org/linux/mongodb-linux-${ARCHITECTURE}-amazon2-${MONGODB_VERSION}.tgz")" != "200" ]; then \
      echo "amazon2 archive for ${MONGODB_VERSION} is unavailable, using pinned fallback"; \
      MONGODB_VERSION=""; \
    fi; \
    if [ -z "${MONGODB_VERSION}" ]; then \
      case "${MONGO_BUILD_VERSION}" in \
        8.0) MONGODB_VERSION="8.0.38" ;; \
        7.0) MONGODB_VERSION="7.0.48" ;; \
        6.0) MONGODB_VERSION="6.0.30" ;; \
        5.0) MONGODB_VERSION="5.0.35" ;; \
        4.4) MONGODB_VERSION="4.4.32" ;; \
        4.2) MONGODB_VERSION="4.2.25" ;; \
        4.0) MONGODB_VERSION="4.0.28" ;; \
        3.6) MONGODB_VERSION="3.6.23" ;; \
      esac; \
    fi; \
    echo "MongoDB version: ${MONGODB_VERSION}" && \
    test -n "${MONGODB_VERSION}" && \
    chmod +x /usr/local/bin/docker-entrypoint.sh && \
    chmod +x /usr/local/bin/docker-healthcheck.sh && \
    ln -s /usr/local/bin/docker-entrypoint.sh /entrypoint.sh && \
    ln -s /usr/local/bin/docker-healthcheck.sh /healthcheck.sh && \
    yum clean all && \
    yum makecache fast && \
    yum update -y && \
    gpg --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4 && \
    curl -o /usr/local/bin/gosu -SL "https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${TARGETARCH}" && \
    curl -o /usr/local/bin/gosu.asc -SL "https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${TARGETARCH}.asc" && \
    gpg --verify /usr/local/bin/gosu.asc && \
    rm /usr/local/bin/gosu.asc && \
    rm -rf /root/.gnupg/ && \
    chmod +x /usr/local/bin/gosu && \
    gosu --version && \
    gosu nobody true && \
    yum install -y --setopt=protected_multilib=false \
        gzip \
        shadow-utils \
        tar \
        tzdata \
    && \
    groupadd -r mongodb && useradd -r mongodb -g mongodb && \
    cd /tmp && \
    mkdir -p mongodb-linux-${ARCHITECTURE} && \
    curl -fsSLo mongodb.tgz "https://fastdl.mongodb.org/linux/mongodb-linux-${ARCHITECTURE}-amazon2-${MONGODB_VERSION}.tgz" && \
    EXPECTED_SHA=$(curl -fsSL "https://fastdl.mongodb.org/linux/mongodb-linux-${ARCHITECTURE}-amazon2-${MONGODB_VERSION}.tgz.sha256" | awk '{print $1}') && \
    ACTUAL_SHA=$(sha256sum mongodb.tgz | awk '{print $1}') && \
    echo "MongoDB sha256: ${ACTUAL_SHA}" && \
    [ -n "${EXPECTED_SHA}" ] && [ "${EXPECTED_SHA}" = "${ACTUAL_SHA}" ] && \
    tar xzf mongodb.tgz -C ./mongodb-linux-${ARCHITECTURE} --strip-components 1 && \
    cd mongodb-linux-${ARCHITECTURE}/bin && \
    mv mongod /usr/local/bin/ && \
    if [ -f mongo ]; then \
      mv mongo /usr/local/bin/; \
    else \
      curl -fsSL -o mongodb-mongosh-${MONGOSH_VERSION}.${ARCHITECTURE}.rpm https://github.com/mongodb-js/mongosh/releases/download/v${MONGOSH_VERSION}/mongodb-mongosh-${MONGOSH_VERSION}.${ARCHITECTURE}.rpm && \
      yum localinstall -y mongodb-mongosh-${MONGOSH_VERSION}.${ARCHITECTURE}.rpm; \
    fi && \
    mongod --version && \
    yum remove -y \
      gzip \
      shadow-utils \
      tar \
    && \
    yum clean all && \
    rm -rf /var/cache/yum && \
    rm -rf /tmp/*

VOLUME [ "/data/db" ]
EXPOSE 27017

ENTRYPOINT [ "docker-entrypoint.sh" ]
CMD [ "mongod", "--bind_ip", "0.0.0.0" ]

HEALTHCHECK --timeout=3s CMD [ "docker-healthcheck.sh" ]
