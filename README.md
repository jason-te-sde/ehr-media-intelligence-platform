# ehr-media-intelligence-platform

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A FastAPI service that ingests synthetic EHR exports, converts them to HL7 FHIR R4 bundles, writes
an LLM summary for each patient, and serves semantic search with a clinician web UI.

It was built as a take-home assessment for a full-stack engineering role. Each of the brief's five
tasks (ingestion, FHIR mapping, summarization, search and the UI) has its own directory.

## Features

- Ingests JSON (FHIR Bundles, arrays or NDJSON), CSV and gzipped CSV, and picks the parser from the
  file.
- Cleans missing fields, mixed date formats, duplicates and conflicting MRNs, with a per-record
  audit log.
- Maps each patient to `Patient`, `Encounter`, `DocumentReference` and `DiagnosticReport`
  resources (fhir.resources R4B models) with internal `urn:uuid:` references.
- Summaries from a local Ollama model, the Anthropic API, or an extractive fallback with no model.
  Each has a confidence level and a disclaimer, the prompt limits it to 200 words, and it is
  cached in SQLite under a hash of the patient id and bundle.
- Semantic search over notes, reports and summaries with `all-MiniLM-L6-v2` embeddings in ChromaDB,
  one hit per patient, filtered by resource type and date range.
- A browser UI with search, result cards, a patient detail view, filters, keyboard navigation and
  ARIA roles.

## Design

Ingestion, FHIR mapping and summarization each write to one SQLite file (`store/store.db`), and
the search index lives in ChromaDB (`store/chroma`). The FastAPI app reads both and serves the API
and the static frontend. When the Ollama model leaves a summary list empty, such as the
diagnoses, the list extracted directly from the bundle fills it in. Diagrams and the project layout are in
[docs/architecture.md](docs/architecture.md).

## Setup

Requires Python 3.11 or newer. Summaries need [Ollama](https://ollama.com/) or an Anthropic API
key; without either, the extractive fallback still works.

```bash
git clone https://github.com/jason-te-sde/ehr-media-intelligence-platform.git
cd ehr-media-intelligence-platform
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .

bash scripts/download_data.sh                                 # Synthea and the MIMIC-IV demo, into data/
python -m backend.ingestion.pipeline data/synthea/fhir/fhir   # canonical patients
python scripts/build_bundles.py                               # FHIR bundles
python scripts/generate_summaries.py                          # optional: model summaries
python scripts/build_index.py                                 # search index

uvicorn backend.api.main:app --port 8000
```

Open <http://127.0.0.1:8000>. CSV sources, such as the MIMIC-IV demo's `hosp/patients.csv.gz`,
ingest with the same command.

The default provider is Ollama with `llama3.2:3b` (`ollama pull llama3.2:3b`). To use the
Anthropic API instead, set `LLM_PROVIDER=anthropic` and `ANTHROPIC_API_KEY`. All settings are in
[docs/configuration.md](docs/configuration.md).

To run in Docker, build a 25-patient demo store from the full one, then build the image:

```bash
python scripts/prepare_demo_data.py --limit 25 --target demo/
docker build -t ehr-media .
docker run -p 7860:7860 ehr-media
```

The app is then at <http://localhost:7860>. Hosting on Hugging Face Spaces, Render or Fly.io is
covered in [docs/deployment.md](docs/deployment.md).

## Testing

```bash
pytest                          # unit and integration tests in backend/tests/
python scripts/verify.py        # every requirement of the brief, against a running server
python scripts/e2e_human.py     # the UI in headless WebKit, through Playwright
```

`verify.py` and the end-to-end scripts need the server on port 8000 with a built store, and the
end-to-end scripts need Playwright. See [docs/testing.md](docs/testing.md).

## Documentation

- [Architecture](docs/architecture.md): data flow, request diagrams and the project layout
- [API](docs/api.md): `POST /search`, `GET /patient/{id}`, `POST /patient/{id}/summarize`,
  `GET /providers` and `GET /health`; Swagger UI is served at `/docs`
- [Configuration](docs/configuration.md): environment variables
- [Deployment](docs/deployment.md): Docker and hosting
- [Testing](docs/testing.md): tests, requirement checks and end-to-end runs

## Data and privacy

The project uses only synthetic or de-identified public data: Synthea (CC0) and the MIMIC-IV
clinical database demo. Neither is committed. `data/`, `store/` and `demo/` are gitignored, and so
is the assessment brief.

## Limitations

- No CI: the tests and checks run locally.
- The embedding model loads on the first search, so the first query after a start is slow.
- Ollama may unload its model between summaries, since requests do not set `keep_alive`.
- The Docker image needs a demo store built locally; it cannot build one from the repository
  alone.
- After a batch of summaries, the index must be rebuilt before summaries match in search.

## Contributing

Add tests under `backend/tests/` for new code. Before pushing, run `pytest`, `scripts/verify.py`
and `scripts/e2e_human.py`. Commit messages follow Conventional Commits (`feat(scope): ...`).

## License

[MIT](LICENSE).
