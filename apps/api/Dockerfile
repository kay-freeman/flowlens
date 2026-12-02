# FlowLens API image: installs the API package, applies migrations on start,
# then serves the FastAPI app with uvicorn.
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app/apps/api

COPY pyproject.toml ./
COPY src ./src
RUN python -m pip install .

COPY alembic.ini ./
COPY migrations ./migrations

RUN useradd --create-home --uid 1000 flowlens
USER flowlens

EXPOSE 8000

HEALTHCHECK --interval=10s --timeout=5s --start-period=20s --retries=5 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/ready')"

CMD ["sh", "-c", "alembic upgrade head && uvicorn flowlens.main:app --host 0.0.0.0 --port 8000"]
