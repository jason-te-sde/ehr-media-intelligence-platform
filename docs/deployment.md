# Deployment

The Docker image serves a small demo store baked in from `demo/` (`demo/store.db` and
`demo/chroma/`) on port 7860. Any platform that runs a Docker image can host it.

## Build the demo store first

`demo/` is gitignored. Build it from a full local store (see Setup in the README), then build the
image from the same checkout:

```bash
python scripts/prepare_demo_data.py --limit 25 --target demo/
docker build -t ehr-media .
docker run -p 7860:7860 ehr-media
```

At start, the entrypoint uses a store mounted at `/data/store` if there is one, and otherwise
copies the baked demo. With neither, it runs `prepare_demo_data.py`, which needs `store/store.db`;
`store/` is excluded from the image, so that step fails. A platform that builds the image from the
GitHub repository therefore needs `demo/` added to its build context, or a prebuilt image.

The image sets `LLM_PROVIDER=anthropic`. Pass `ANTHROPIC_API_KEY` to get model summaries; without
it, the demo shows the extractive summaries that `prepare_demo_data.py` stored.

## Hugging Face Spaces

1. Sign in at <https://huggingface.co> and create a new Space with the Docker SDK.
2. Clone the empty Space repo locally:
   ```bash
   git clone https://huggingface.co/spaces/<your-username>/<space-name>
   cd <space-name>
   # Copy your project files in (or use the Space's `Files` UI to upload)
   ```
3. Make sure these are in the Space root:
   - `Dockerfile`
   - `backend/`, `frontend/`, `scripts/`, `requirements.txt`, `pyproject.toml`
   - `demo/store.db` and `demo/chroma/` (built by `python scripts/prepare_demo_data.py --limit 25`)
4. Add this YAML block at the top of the Space's `README.md` so Hugging Face picks the right SDK:
   ```yaml
   ---
   title: EHR Media Intelligence
   emoji: 🩺
   colorFrom: blue
   colorTo: indigo
   sdk: docker
   pinned: false
   ---
   ```
5. Optional: under Settings, Variables and secrets, add `ANTHROPIC_API_KEY` to enable model
   summaries.
6. `git add . && git commit -m "deploy" && git push`. The app is served at
   `https://<your-username>-<space-name>.hf.space`.

## Render

Render can build from a GitHub repository, but that repository has no `demo/`. Push an image
built locally (as above) to a container registry, then create a Render web service from that
image and set `ANTHROPIC_API_KEY`.

## Fly.io

From a checkout where `demo/` is built:

```bash
fly launch --name ehr-media --no-deploy
fly secrets set ANTHROPIC_API_KEY=sk-ant-...
fly deploy
```

## Self-host

Run the image on any host with Docker, as above, behind a reverse proxy such as Caddy or nginx
for TLS. To serve the full dataset instead of the demo, mount a store at `/data/store`.
