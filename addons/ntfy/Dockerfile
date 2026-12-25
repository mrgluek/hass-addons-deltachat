ARG BUILD_FROM=ghcr.io/home-assistant/base-debian:bookworm
FROM ${BUILD_FROM}

ENV LANG=C.UTF-8 \
    PYTHONUNBUFFERED=1 \
    DEBIAN_FRONTEND=noninteractive

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    python3-pip \
    python3-venv \
    git \
    curl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

ARG BOT_REPO=deltachat_ntfy
ARG BOT_REF=v1.9.1
RUN (git clone --depth 1 -b ${BOT_REF} https://github.com/mrgluek/${BOT_REPO}.git /app 2>/dev/null || \
     git clone --depth 1 -b ${BOT_REF} https://git.gluek.info/gluek/${BOT_REPO}.git /app 2>/dev/null || \
     git clone --depth 1 https://github.com/mrgluek/${BOT_REPO}.git /app || \
     git clone --depth 1 https://git.gluek.info/gluek/${BOT_REPO}.git /app)

# Since bot 1.9.0 requirements.txt is a complete hash-locked file (all transitive deps pinned).
# Bookworm's pip 23.0.1 cannot match the extra in deltabot-cli's "deltachat2[full]>=0.10.0"
# dependency against the pin "deltachat2==0.10.0" and fails with "all requirements must have their
# versions pinned with ==". For a locked file --no-deps installs exactly the hashed set; hash checking
# stays on. Older bot tags list only direct dependencies and need pip to resolve the rest.
RUN if grep -q -- '--hash=' requirements.txt; then lock="--require-hashes --no-deps"; else lock=""; fi && \
    pip3 install --no-cache-dir --break-system-packages $lock -r requirements.txt

COPY run.sh /run.sh
RUN chmod a+x /run.sh

VOLUME ["/data"]
ENV DC_DB_DIR=/data \
    DB_PATH=/data/ntfy.db \
    PORT=8080

EXPOSE 8080
CMD [ "/run.sh" ]
