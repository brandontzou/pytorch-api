# -------- Builder Stage --------
FROM python:3.13-slim AS builder

WORKDIR /app

RUN pip install --no-cache-dir poetry==2.3.2 poetry-plugin-export==1.8.0

ENV POETRY_NO_INTERACTION=1 \
    POETRY_VIRTUALENVS_CREATE=false

COPY pyproject.toml poetry.lock ./

RUN poetry export -f requirements.txt --only main --without-hashes -o requirements.txt


# -------- Runtime Stage --------
FROM python:3.13-slim AS runtime

WORKDIR /app

COPY --from=builder /app/requirements.txt ./requirements.txt

RUN pip install --no-cache-dir -r requirements.txt \
    && python -c "import os,shutil; site='/usr/local/lib/python3.13/site-packages'; \
    [shutil.rmtree(os.path.join(r,d), ignore_errors=True) for r,ds,fs in os.walk(site) for d in list(ds) if d == '__pycache__']; \
    [os.remove(os.path.join(r,f)) for r,ds,fs in os.walk(site) for f in fs if f.endswith(('.pyc','.pyo'))]" || true

# COPY APP + MODEL
COPY src ./src
COPY distilbert-base-uncased-finetuned-sst2 ./distilbert-base-uncased-finetuned-sst2

EXPOSE 8000

# Healthcheck hits project endpoint
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/project/health').read()" || exit 1

CMD ["python", "-m", "uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]