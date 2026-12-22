# API

Interactive docs at `/docs` (Swagger) and `/redoc` once the server is up.

## `POST /search`

```bash
curl -X POST http://127.0.0.1:8000/search -H "Content-Type: application/json" -d '{
  "query": "alzheimer cognitive decline",
  "top_k": 5,
  "resource_types": ["DocumentReference"],
  "date_from": "2010-01-01",
  "date_to":   "2020-12-31"
}'
```

Returns top-N patient-deduped hits. Each hit:

```jsonc
{
  "patient_id":      "00744bef-...",
  "mrn":             "MRN-10839608360387050",
  "display_name":    "Jamison785 Denesik803",
  "resource_type":   "DocumentReference",   // matched item's FHIR type
  "resource_date":   "1998-06-28",
  "relevance_score": 0.42,                  // 0 to 1, higher = closer
  "snippet":         "1998-06-28 # Chief Complaint…",
  "summary_snippet": "Patient is presenting with alzheimer's disease…",
  "summary_source":  "ai"                   // ai | extractive | none
}
```

Filter-only mode is supported: leave `query` empty when at least one of `resource_types` / `date_from` / `date_to` is set; results come back newest-first.

## `GET /patient/{id}`

Full FHIR view + AI summary + linked resources (notes, reports). Used by the modal.

## `POST /patient/{id}/summarize[?force=true&provider=anthropic]`

On-demand LLM summarization. Caches in SQLite by default; `?force=true` bypasses the cache. `?provider=` overrides `LLM_PROVIDER` per request.

## `GET /providers`

Lists configured LLM providers + their healthcheck status. Drives the frontend's provider selector.

## `GET /health`

Plain `{"status":"ok"}` for load balancer pings.
