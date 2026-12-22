# Testing

There are three layers. Only the first runs without a built store and a running server.

## Unit and integration tests

```bash
pytest
```

The suite in `backend/tests/` covers the cleaner, the canonical models, the FHIR mappers, bundle
assembly and storage, summarization (with the Anthropic SDK mocked) and search. The search tests
seed a small ChromaDB collection per test instead of the full Synthea index, and load the
`all-MiniLM-L6-v2` model, which is downloaded on first use. Edge-case input lives in
`backend/tests/data/edge_cases.json`.

## Requirement checks

```bash
uvicorn backend.api.main:app --port 8000   # in another terminal, with a built store
python scripts/verify.py
```

`scripts/verify.py` checks each requirement of the assessment brief against the live server, the
SQLite store and ChromaDB, with no mocks, and prints one PASS, PARTIAL, FAIL or MANUAL line per
requirement with the evidence. It covers ingestion (T1.1 to T1.5), FHIR mapping (T2.1 to T2.5),
summarization (T3.1 to T3.5), search (T4.1 to T4.5, including a latency check against the
brief's 2-second budget) and the UI (T5.1 to T5.6, from the end-to-end run), plus four
deliverable checks. The deliverable check `D.pytest` runs `.venv/bin/pytest`, so it expects the
virtual environment at `.venv/`.

The reports it produces (`VERIFICATION_REPORT*.md`) are regenerated on demand and are not
committed.

## End-to-end UI tests

```bash
pip install playwright && playwright install webkit
python scripts/e2e_human.py
```

The end-to-end scripts drive the UI in headless WebKit through Playwright, against the server on
port 8000:

- `e2e_human.py` types a query a character at a time, opens a result, requests an AI summary from
  the real provider, expands a linked resource and closes the modal with Escape.
- `e2e_smoke.py` asserts search, filter chips, the date range, result cards and the detail modal.
- `e2e_ai_button.py` checks that the summary button shows a backend error, such as a missing API
  key, inside the modal.
- `e2e_screenshot.py` captures the landing page, a results page and the open modal.
