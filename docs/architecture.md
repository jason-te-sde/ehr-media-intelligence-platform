# Architecture

The project has five parts, one per task of the assessment brief. Ingestion, FHIR mapping and
summarization each write to one SQLite file (`store/store.db`), and the search index lives in
ChromaDB (`store/chroma`). The FastAPI app reads both and serves the API and the static frontend.

## Data flow

```mermaid
flowchart TD
    A1[Synthea FHIR JSON]:::src --> T1
    A2[MIMIC-IV CSV]:::src --> T1
    A3[NDJSON / array exports]:::src --> T1

    T1["**Task 1: Ingestion**<br/>parse → clean → audit log<br/>CanonicalPatient (Pydantic v2)"]:::task --> DB[(SQLite<br/>canonical_patients)]:::store

    DB --> T2["**Task 2: FHIR R4**<br/>Patient + Encounter +<br/>DocumentReference +<br/>DiagnosticReport<br/>urn:uuid: internal refs"]:::task

    T2 --> DB2[(SQLite<br/>bundles)]:::store

    DB2 --> T3["**Task 3: LLM summary**<br/>chief_concern · diagnoses<br/>· recent_media · anomalies<br/>· confidence · disclaimer<br/>≤ 200 words"]:::task

    subgraph providers["Provider abstraction"]
        P1[Ollama llama3.2:3b<br/>local default]:::prov
        P2[Anthropic API<br/>claude-haiku-4-5]:::prov
        P3[Extractive fallback<br/>deterministic, no LLM]:::prov
    end
    T3 <--> providers

    T3 --> DB3[(SQLite<br/>summaries<br/>cache by sha256)]:::store

    DB2 --> T4
    DB3 --> T4

    T4["**Task 4: Semantic search**<br/>all-MiniLM-L6-v2 384-d<br/>ChromaDB cosine HNSW<br/>patient-level dedupe"]:::task

    T4 --> API[/POST /search<br/>GET /patient/:id<br/>POST /summarize<br/>GET /providers/]:::api

    API --> T5["**Task 5: Clinician UI**<br/>Tailwind + Vanilla JS<br/>search · cards · modal<br/>resource-type dropdown<br/>date range · ARIA"]:::task

    classDef src     fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e;
    classDef task    fill:#f0fdf4,stroke:#15803d,color:#14532d;
    classDef store   fill:#fef9c3,stroke:#a16207,color:#713f12;
    classDef prov    fill:#fae8ff,stroke:#a21caf,color:#581c87;
    classDef api     fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
```

## Search request

```mermaid
sequenceDiagram
    autonumber
    participant UI as Browser
    participant API as FastAPI /search
    participant Idx as ChromaDB
    participant Cache as SQLite summaries
    UI->>API: POST {query, top_k=5, filters}
    API->>Idx: query_embeddings + where
    Idx-->>API: top_k×5 raw hits
    API->>API: dedupe by patient_id, keep best
    API->>Cache: SELECT summary WHERE patient_id IN (...)
    Cache-->>API: cached summaries (if any)
    API-->>UI: 5 hits with summary_snippet + relevance_score
    UI->>UI: render cards (300 ms debounce + race guard)
```

## On-demand summary request

```mermaid
sequenceDiagram
    autonumber
    participant UI as Modal
    participant API as POST /summarize
    participant Cache as SQLite summaries
    participant LLM as Ollama / Anthropic
    UI->>API: POST patient/{id}/summarize
    API->>Cache: get_for_patient(pid)
    alt cache hit
        Cache-->>API: cached summary
        API-->>UI: 200 cached=true
    else cache miss
        API->>LLM: bundle_to_text + system prompt
        LLM-->>API: JSON (chief_concern, ...)
        API->>API: validate schema · enforce ≤200 words · fill empty arrays from deterministic extraction
        API->>Cache: save(sha256(pid+bundle), summary)
        API-->>UI: 200 cached=false
    end
```

## Project structure

```
.
├── backend/
│   ├── ingestion/             # Task 1: parsers, cleaner, audit log
│   ├── fhir/                  # Task 2: R4B mappers, bundle assembly, SQLite store
│   ├── summarize/             # Task 3: LLM providers, prompts, cache, extractive fallback
│   ├── search/                # Task 4: embedding + ChromaDB index
│   ├── api/                   # FastAPI routes
│   └── tests/                 # pytest suite
├── frontend/                  # Task 5: index.html + app.js (Vanilla JS, Tailwind CDN)
├── scripts/
│   ├── download_data.sh
│   ├── build_bundles.py       # ingest → FHIR Bundles
│   ├── generate_summaries.py  # batch LLM summarization
│   ├── build_index.py         # populate ChromaDB
│   ├── prepare_demo_data.py   # 25-patient demo subset
│   ├── verify.py              # requirement checks against a running server
│   ├── e2e_human.py           # Playwright UI test (real browser, real LLM call)
│   └── docker_entrypoint.sh
├── demo/                      # generated demo store, baked into the Docker image
├── store/                     # gitignored; the full store
├── data/                      # gitignored; Synthea + MIMIC raw
├── Dockerfile
├── .dockerignore
├── requirements.txt
├── pyproject.toml
└── README.md
```

## Built with

- [Synthea](https://github.com/synthetichealth/synthea): synthetic FHIR R4 patient data
- [MIMIC-IV demo](https://physionet.org/content/mimic-iv-demo/2.2/): de-identified ICU records
- [`fhir.resources`](https://github.com/nazrulworld/fhir.resources): Pydantic FHIR R4B models
- [sentence-transformers](https://www.sbert.net/): `all-MiniLM-L6-v2` 384-dimension embeddings
- [ChromaDB](https://www.trychroma.com/): embedded vector store with HNSW and metadata filters
- [Ollama](https://ollama.com/): local LLM runtime

The clinical guidance in the prompts follows the [HL7 FHIR R4 specification](https://hl7.org/fhir/R4/)
and the assessment brief.
