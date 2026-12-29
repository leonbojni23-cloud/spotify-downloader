FROM python:3.12-slim-bookworm

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PATH="/root/.deno/bin:${PATH}"

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    ffmpeg \
    git \
    && rm -rf /var/lib/apt/lists/*

# spotDL uses yt-dlp; Deno is required for some YouTube formats.
RUN curl -fsSL https://deno.land/install.sh | sh

# Install the exact code from this fork, not a separate third-party build.
RUN pip install --no-cache-dir "git+https://github.com/leonbojni23-cloud/spotify-downloader.git@master"

WORKDIR /app
EXPOSE 8800

# Railway injects PORT at runtime. Keep the process alive for the web UI and
# its download sessions; files remain temporary to the running container.
CMD ["sh", "-c", "exec spotdl web --host 0.0.0.0 --port ${PORT:-8800} --keep-sessions"]
