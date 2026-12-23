ARG BUILD_FROM=ghcr.io/home-assistant/base-debian:bookworm
FROM ${BUILD_FROM} AS app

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
ARG BOT_REF=v2.44.0
RUN (git clone --depth 1 -b ${BOT_REF} https://github.com/mrgluek/${BOT_REPO}.git /app 2>/dev/null || \
     git clone --depth 1 -b ${BOT_REF} https://git.gluek.info/gluek/${BOT_REPO}.git /app 2>/dev/null || \
     git clone --depth 1 https://github.com/mrgluek/${BOT_REPO}.git /app || \
     git clone --depth 1 https://git.gluek.info/gluek/${BOT_REPO}.git /app)

# build_rlottie.sh of the cloned bot (if this BOT_REF has one) goes to the compiler stage below.
# Only the script is handed over, so an unchanged one keeps the compiled library cached.
RUN mkdir /rlottie-src && \
    if [ -f /app/build_rlottie.sh ]; then cp /app/build_rlottie.sh /rlottie-src/; fi

# rlottie (renders .tgs stickers) built from the pinned upstream commit of the bot's build_rlottie.sh,
# like in the bot's own Dockerfile: the library in the rlottie-python wheel lacks upstream security
# fixes. Same base as the final image (same glibc); the compiler does not reach that image.
FROM ${BUILD_FROM} AS rlottie
COPY --from=app /rlottie-src/ /tmp/rlottie-src/
RUN mkdir /out && \
    if [ -f /tmp/rlottie-src/build_rlottie.sh ]; then \
        apt-get update && \
        apt-get install -y --no-install-recommends ca-certificates cmake g++ git make && \
        sh /tmp/rlottie-src/build_rlottie.sh /out; \
    fi

FROM app

# The bot's requirements.txt is a complete hash-locked file (uv, all transitive deps pinned) since
# 2.40.0, as is build-requirements.txt (setuptools/wheel for the source-only pyaes and pypng).
# Debian bookworm's pip 23.0.1 cannot match the extra in deltabot-cli's "deltachat2[full]>=0.10.0"
# dependency against the pin "deltachat2==0.10.0" and fails with "all requirements must have their
# versions pinned with ==". --no-deps is correct for a complete lock: pip installs exactly the
# hashed set and never resolves anything on its own. Hash checking stays on.
RUN pip3 install --no-cache-dir --break-system-packages --require-hashes -r build-requirements.txt && \
    pip3 install --no-cache-dir --break-system-packages --require-hashes --no-build-isolation --no-deps -r requirements.txt

# The library of the wheel and its copies give way to the one built above. The build fails rather than
# ship rlottie-python with the wheel's library (e.g. a bot that has the package but no build script).
COPY --from=rlottie /out/ /tmp/rlottie/
RUN dir=$(python3 -I -c 'import importlib.util as u, os; s = u.find_spec("rlottie_python"); print(os.path.dirname(s.origin) if s else "")') && \
    if [ -n "$dir" ]; then \
        rm -f "$dir"/librlottie.so* && \
        cp /tmp/rlottie/librlottie.so /tmp/rlottie/librlottie.commit "$dir"/ && \
        python3 -I -c 'import rlottie_python'; \
    fi && \
    rm -rf /tmp/rlottie

COPY run.sh /run.sh
RUN chmod a+x /run.sh

VOLUME ["/data"]
ENV DC_DB_DIR=/data \
    DB_PATH=/data/bridge.db \
    USERBOT_SESSION_PATH=/data/userbot_session \
    XDG_CONFIG_HOME=/data

CMD [ "/run.sh" ]
