FROM astral/uv:python3.13-alpine

WORKDIR /code
ENV PATH="/code/.venv/bin:$PATH"

COPY pyproject.toml ./
RUN uv sync --no-dev --no-cache

COPY ingest_data.py .

ENTRYPOINT ["python", "ingest_data.py"]