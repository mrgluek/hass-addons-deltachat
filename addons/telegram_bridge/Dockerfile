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

ARG BOT_REPO=deltachat_telegram_bridge
ARG BOT_REF=v2.41.0
RUN (git clone --depth 1 -b ${BOT_REF} https://github.com/mrgluek/${BOT_REPO}.git /app 2>/dev/null || \
     git clone --depth 1 -b ${BOT_REF} https://git.gluek.info/gluek/${BOT_REPO}.git /app 2>/dev/null || \
     git clone --depth 1 https://github.com/mrgluek/${BOT_REPO}.git /app || \
     git clone --depth 1 https://git.gluek.info/gluek/${BOT_REPO}.git /app)

# The bot's requirements.txt is a complete hash-locked file (uv, all transitive deps pinned) since
# 2.40.0, as is build-requirements.txt (setuptools/wheel for the source-only pyaes and pypng).
# Debian bookworm's pip 23.0.1 cannot match the extra in deltabot-cli's "deltachat2[full]>=0.10.0"
# dependency against the pin "deltachat2==0.10.0" and fails with "all requirements must have their
# versions pinned with ==". --no-deps is correct for a complete lock: pip installs exactly the
# hashed set and never resolves anything on its own. Hash checking stays on.
RUN pip3 install --no-cache-dir --break-system-packages --require-hashes -r build-requirements.txt && \
    pip3 install --no-cache-dir --break-system-packages --require-hashes --no-build-isolation --no-deps -r requirements.txt

COPY run.sh /run.sh
RUN chmod a+x /run.sh

VOLUME ["/data"]
ENV DC_DB_DIR=/data \
    DB_PATH=/data/bridge.db \
    USERBOT_SESSION_PATH=/data/userbot_session \
    XDG_CONFIG_HOME=/data

CMD [ "/run.sh" ]
