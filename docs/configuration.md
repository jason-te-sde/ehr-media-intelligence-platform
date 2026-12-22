# Configuration

All settings are environment variables. Only `ANTHROPIC_API_KEY` is required, and only for
summaries from the Anthropic API.

| Variable | Default | Purpose |
|---|---|---|
| `LLM_PROVIDER` | `ollama` (`anthropic` in the Docker image) | `ollama` or `anthropic`. Picks the summarization backend. |
| `OLLAMA_HOST` | `http://127.0.0.1:11434` | Ollama daemon URL. |
| `OLLAMA_MODEL` | `llama3.2:3b` | Pulled Ollama model id. |
| `ANTHROPIC_API_KEY` | _(unset)_ | Required when `LLM_PROVIDER=anthropic`. |
| `ANTHROPIC_MODEL` | `claude-haiku-4-5` | Anthropic model id. |
| `STORE_DIR` | `/app/store` | Docker entrypoint only: directory holding `store.db` and `chroma/`. |
| `PORT` | `7860` | Docker entrypoint only: the port uvicorn binds. Run locally, the port is uvicorn's `--port` flag. |

`.env.example` lists the key. The server reads the process environment; `scripts/generate_summaries.py`
also loads a `.env` file when `python-dotenv` is installed.

`POST /patient/{id}/summarize?provider=...` overrides `LLM_PROVIDER` for one request, and
`scripts/generate_summaries.py --provider ...` for one batch.
