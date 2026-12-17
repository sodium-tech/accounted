FROM python:3.12-slim@sha256:57cd7c3a7a273101a6485ba99423ee568157882804b1124b4dd04266317710de

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    HOME=/tmp \
    PORT=8080

# Pull the trixie point-release security fixes (perl-base, gzip, libpcre2-8-0,
# ...) that post-date this pinned base image digest. CVE-2025-69720
# (libncursesw6/libtinfo6/ncurses-base/ncurses-bin) and CVE-2026-9538
# (perl-base) have no fix published upstream yet and remain after this.
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN groupadd --system --gid 10001 validator && \
    useradd --system --uid 10001 --gid validator --home-dir /nonexistent --shell /usr/sbin/nologin validator

WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir --requirement requirements.txt && \
    rm -rf /root/.cache

COPY --chown=validator:validator server.py ./server.py

USER validator
EXPOSE 8080
ENTRYPOINT ["python", "server.py"]
