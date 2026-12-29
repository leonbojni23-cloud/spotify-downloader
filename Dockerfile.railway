FROM python:3.12-slim-bookworm

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
COPY pyproject.toml README.md LICENSE /src/
COPY spotdl /src/spotdl

# Install this fork's source and its declared runtime dependencies.
RUN pip install --no-cache-dir /src

WORKDIR /app
EXPOSE 8800

CMD ["sh", "-c", "exec spotdl web --host 0.0.0.0 --port ${PORT:-8800} --keep-sessions"]
