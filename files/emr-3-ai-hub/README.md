# emr-3-ai-hub

OpenMRS Reference Application 3 (`nightly-chartsearch`) with **QueryStore on Elasticsearch 8.13.4**, the **prebuilt OpenClinAI HIV dataset baseline** (MariaDB dump + pre-embedded 514k-doc QueryStore snapshot + `all-MiniLM-L6-v2` ONNX embedder), **`openmrs-ai-engine`** (`ghcr.io/pmanko/openmrs-ai-engine:latest`), and **`llama-router`** (`llama.cpp` Router Mode).

## Architecture

- **OpenMRS core stack (`gateway`, `frontend`, `backend`, `db`):** Reference Application 3 `nightly-chartsearch` images on host port `8889:80` (configurable via `GATEWAY_PORT`). `frontend` sets `SPA_CONFIG_URLS=/openmrs/spa/config-chartsearchai.json` so the bundled O3 omnibar, ChartSearchAI `/ask` query-results view, `/model` profile switcher, and omnibar command providers replace the default top-nav search icon.
- **QueryStore CQRS Read Store (`elasticsearch`):** Single-node Elasticsearch 8.13.4 storing all 10 `querystore_*` indices (514,682 pre-embedded documents from the HIV baseline).
- **Idempotent Prebuilt HIV Baseline Init (`hiv-db-probe`, `hiv-baseline-stage`, `hiv-baseline-db`):** Inspects MariaDB and Elasticsearch state, pulls `HIV_BASELINE_IMAGE` anonymously from GHCR with SHA-256 verification only when restore is needed, restores the Elasticsearch snapshot and `all-MiniLM-L6-v2` assets, and records baseline completion properties.
- **Clinical AI Engine (`openmrs-ai-engine`):** Multi-arch (`linux/amd64` + `linux/arm64`) standalone clinical reasoning service (`ghcr.io/pmanko/openmrs-ai-engine:latest`). Reads patient records over REST from QueryStore under a least-privileged service account (`openmrs-ai-engine`) and runs optional in-process clinical enrichers and DDInter 2.0 medication-safety checks (`OPENMRS_AI_ENABLED_ENRICHERS=who_smart_hiv_kb,terminology_kb,drug_safety_packs`), eliminating any separate DDI container.
- **Model Router (`llama-router`):** In-stack `ghcr.io/ggml-org/llama.cpp` Router Mode server configured via `router/llama-router.ini` and sharing the persistent `llm-models` volume.
- **Automated OpenMRS Wiring (`models-init`, `hub-config-init`):**
  - `models-init` prepares write permissions on `llm-models` before `llama-router` mounts it read-only.
  - `hub-config-init` reconciles the `OpenMRS AI Engine Patient Reader` role and service account, wires `chartsearchai.hub.endpointUrl`, `chartsearchai.hub.presets`, and `bundled` Global Properties, triggers `searchindexupdate`, and optionally provisions `eval-*` research accounts when `EVALUATION_PASSWORD` is set.
- **Observability (`monitoring-init`, `loki`, `alloy`, `grafana`):** Matches `emr-3-ai`.

## Configuration & Secrets

1. Copy `env.template` to `.env` and set strong random values for all `CHANGE_ME_*` variables. Never commit plaintext `.env` files.
2. `deploy.env` sets `DESTROY_VOLUMES=false` and `HEALTH_CHECK_TIMEOUT=2400` so MariaDB data, Elasticsearch indices, and downloaded GGUF weights persist across redeploys.
3. Optional evaluation accounts: set `EVALUATION_PASSWORD` in `.env` if you want `hub-config-init` to provision the 7 `eval-*` accounts.

## Inference Backend Modes

### Mode A — Self-Hosted `llama.cpp` Router (Default)

By default, `OPENMRS_AI_SOUTHBOUND_PROVIDER=openai-compatible`, `OPENMRS_AI_LLM_BASE_URL=http://llama-router:8077`, and `OPENMRS_AI_PRELOAD_MODELS=gemma-4-12b,gemma-e4b,qwen3.5-9b`. `openmrs-ai-engine` downloads and SHA-256 verifies pinned GGUFs into `/app/models` (`llm-models`), manages GPU residency via byte-budget LRU eviction (`OPENMRS_AI_ROUTER_VRAM_BUDGET_MIB`), and shares `llama-router` with `chartsearchai`'s `bundled` provider.

On Apple Silicon hosts wanting host Metal GPU acceleration outside Linux Docker, run a Metal `llama-server` on host port `8077` with `OPENMRS_AI_LLM_BASE_URL=http://host.docker.internal:8077` and `OPENMRS_AI_ROUTER_VRAM_BUDGET_MIB=40960`.

### Mode B — Remote OpenRouter / OpenAI-Compatible Endpoint

To route `openmrs-ai-engine` to OpenRouter instead of the in-stack `llama-router`, set in `.env`:

```dotenv
OPENMRS_AI_SOUTHBOUND_PROVIDER=openrouter
OPENROUTER_API_KEY=<your-openrouter-key>
OPENMRS_AI_PRELOAD_MODELS=
```

Optional per-alias overrides can be supplied via `OPENMRS_AI_MODEL_MAP`.

## Verification & Evaluation

Use [`openmrs-chartsearchai-evals`](https://github.com/pmanko/openmrs-chartsearchai-evals) (`chartsearchai-eval doctor` and `chartsearchai-eval run quickstart-3 --configure-gp`) to verify QueryStore health, synthetic patient readiness, and clinical answer quality against this stack.
