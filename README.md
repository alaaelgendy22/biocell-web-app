# BioCell 3D Cell Detection & Tracking

> **Status:** research handoff and full-stack visualization prototype. Detection accuracy is not claimed. See [EVIDENCE.md](EVIDENCE.md) for a claim-by-claim map to inspectable code and executed artifacts.

## Overview

BioCell combines two related but distinct pieces of work:

1. A 3D cell-detection research pipeline and HOCT feature handoff under [`research/detection_v2/`](research/detection_v2/).
2. A FastAPI application for uploading 3D + time microscopy volumes, inspecting detections and lineages, reviewing statistics, and exporting results.

The web application currently uses a deliberately simple threshold/local-maxima detector with nearest-neighbor linking. It keeps the product workflow testable while preserving stable `load_volume()` and `run_pipeline()` interfaces for a future detector. It must not be interpreted as the research notebook pipeline or as a validated biological model.

## Key features

- Slice and maximum-intensity-projection viewer with detection overlays
- Timepoint navigation for 4D microscopy volumes
- Lineage tree and track statistics
- CSV and annotated MP4 exports
- File-backed job lifecycle through FastAPI
- Optional read-only LLM narration of stored results
- Executed research notebook and evidence ledger for traceable claims

## Architecture

```mermaid
flowchart LR
    A[TIFF or zipped Zarr upload] --> B[FastAPI job API]
    B --> C[Volume loader]
    C --> D[Replaceable detection and tracking pipeline]
    D --> E[result.json and export artifacts]
    E --> F[Slice viewer]
    E --> G[Lineage and statistics]
    E --> H[CSV and MP4 exports]
    E --> I[Optional read-only LLM narration]
```

The frontend is served by FastAPI, so the prototype has no separate frontend build step. Runtime job files are stored under `backend/jobs/`; there is no database or external queue.

## Technology stack

| Area | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Scientific imaging | NumPy, SciPy, scikit-image, tifffile, Zarr |
| Frontend | HTML, CSS, vanilla JavaScript, D3.js, Chart.js |
| Media and packaging | OpenCV, Pillow, Docker |
| Optional narration | Anthropic or OpenAI SDKs |

## Verified project evidence

The repository records the following inspectable outputs:

- An executed notebook with 70 executed code cells and 144 outputs across four dataset runs
- Structured output containing 229,629 node rows and 204,232 edge rows
- A comparative audit reporting an estimated retained-memory reduction from about 4.30 GiB to 0.78 GiB
- Four example volumes processed in approximately 22.6 minutes in the recorded research audit

These figures describe recorded execution artifacts, not model accuracy, production performance, or a benchmark against competing systems. See [EVIDENCE.md](EVIDENCE.md) for the exact source and boundary of each claim.

## Project structure

```text
.
├── backend/
│   ├── main.py            # API, job lifecycle, slices, results, and exports
│   ├── pipeline.py        # Current baseline detector and tracker
│   ├── llm.py             # Optional read-only chat and report layer
│   ├── video_export.py    # Annotated MP4 rendering
│   └── test_e2e.py        # Synthetic end-to-end check
├── frontend/
│   ├── app.js             # Upload and job workflow
│   ├── viewer.js          # Slice and MIP viewer
│   ├── lineage.js         # D3 lineage tree
│   └── stats.js           # Chart.js statistics
├── research/detection_v2/ # Research pipeline and handoff artifacts
├── EVIDENCE.md
└── Dockerfile
```

## Accepted inputs

- `.tif` or `.tiff`: one 16-bit volume shaped `(T, Z, Y, X)`
- `.zip`: an archive containing a `.zarr` directory at the archive root or one level below it

Uploads are limited to 2 GiB and validated by extension before processing.

## Setup

### Docker

```bash
docker build -t biocell-web-app .
docker run --rm -p 8000:8000 biocell-web-app
```

Open [http://localhost:8000](http://localhost:8000). To retain job data between container runs:

```bash
docker run --rm -p 8000:8000 -v biocell-jobs:/app/backend/jobs biocell-web-app
```

### Local Python environment

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1

python -m pip install -r backend/requirements.txt
uvicorn backend.main:app --reload
```

Then open [http://localhost:8000](http://localhost:8000).

## Optional LLM configuration

The application works without an LLM key. Chat and report endpoints return a configuration error when no supported key is present.

Copy `.env.example` to `.env`, select a provider, and set the corresponding key:

```dotenv
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
```

The Anthropic path was exercised during development. The OpenAI path is implemented but remains unverified against a live key. The narration layer reads stored `result.json` values through read-only tools; it does not compute or modify tracking results.

## Usage

1. Start the application and open the browser interface.
2. Upload a supported TIFF or zipped Zarr volume.
3. Wait for the job to complete.
4. Inspect slices, detections, lineages, and statistics.
5. Export CSV or annotated MP4 output as needed.
6. Optionally use the grounded chat or report features after configuring a provider key.

## Testing

Install the backend dependencies, then run:

```bash
python -m unittest backend/test_e2e.py
```

The test creates a synthetic 4D TIFF and checks health, job lifecycle, result schemas, statistics, and expected 404 handling. It requires the scientific-imaging dependencies in `backend/requirements.txt`.

## Technical decisions

- **Replaceable pipeline boundary:** the application depends on stable loader and pipeline interfaces, keeping research-model replacement isolated from the UI and API.
- **File-backed prototype storage:** job artifacts remain inspectable and avoid database setup, with an explicit tradeoff in concurrency and durability.
- **Read-only LLM layer:** generated explanations are grounded in stored results and cannot change detections or tracks.
- **Evidence ledger:** research claims point to executed notebooks, source files, or audit artifacts instead of relying on unsupported summary statements.

## Limitations

- The current web pipeline is a baseline stub, not a validated detector or tracker.
- The prototype has no authentication, database, distributed job queue, or production concurrency controls.
- Detection recall, Edge Jaccard, Division Jaccard, and competition scores are not claimed.
- The OpenAI narration path and deployment configuration require environment-specific verification.
- Large volumes can be CPU-, memory-, and storage-intensive.
