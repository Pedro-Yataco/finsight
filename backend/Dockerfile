FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONPATH=/app

WORKDIR /app

# Dependencies first: this layer stays cached until pyproject.toml changes.
COPY pyproject.toml ./
RUN pip install --no-cache-dir .

# Application source.
COPY app ./app
COPY tests ./tests

# Run unprivileged. yfinance needs a writable HOME for its on-disk cache,
# so the user is created with one.
RUN useradd --create-home --uid 1000 finsight && chown -R finsight:finsight /app
USER finsight

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=45s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"

# The MCP server is not a separate process: FastAPI spawns it as a stdio
# subprocess on startup (see app/mcp/client.py).
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
