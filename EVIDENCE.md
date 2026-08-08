# Evidence Ledger

This project contains two related but distinct artifacts: an executed research notebook and a full-stack web application prototype. The notebook demonstrates an earlier cell-detection/HOCT workflow; the web app currently uses a simpler replaceable detection/tracking stub.

| Claim | Inspectable evidence | Boundary |
|---|---|---|
| Implemented 3D + time workflow on four test volumes | [`Final_cell_detection_tracking.ipynb`](Final_cell_detection_tracking.ipynb), executed cells 58-77 | The notebook contains 70 executed code cells and 144 outputs, including four dataset runs and export visualizations |
| Built a GPU-ready detection research module | [`research/detection_v2/biohub_detection_architect.ipynb`](research/detection_v2/biohub_detection_architect.ipynb) | Lazy Zarr/GEFF I/O, anisotropic 3D U-Net, adaptive heatmaps, FP32-safe loss, physical NMS, and 19-D HOCT handoff |
| Audited memory and runtime | [`research/detection_v2/comparative_audit.pdf`](research/detection_v2/comparative_audit.pdf), pages 1-2 | Records ~4.30 GiB to ~0.78 GiB retained-memory estimate and four example volumes processed in ~22.6 minutes |
| Generated structured tracking output | Notebook cells 61-62 and 76-77 | Recorded outputs show 229,629 node rows, 204,232 edge rows, and 433,861 combined submission rows; row count is not an accuracy score |
| Built interactive result exploration | [`frontend/viewer.js`](frontend/viewer.js), [`frontend/lineage.js`](frontend/lineage.js), [`frontend/stats.js`](frontend/stats.js) | Reviewers can inspect slice/MIP rendering, lineage visualization, and dashboard logic |
| Implemented a FastAPI job and export layer | [`backend/main.py`](backend/main.py), [`backend/video_export.py`](backend/video_export.py) | API routes cover upload/chunking, job state, frame retrieval, CSV, annotated MP4, grounded chat, and reports |
| Added a repeatable synthetic E2E check | [`backend/test_e2e.py`](backend/test_e2e.py) | The test generates a synthetic 4D TIFF and checks health, job lifecycle, result schemas, stats, and 404 handling; a successful run is not claimed in this repository snapshot |
| Kept LLM narration read-only | [`backend/llm.py`](backend/llm.py) | Tool functions read `result.json`; they do not compute or modify tracking results |

## Important honesty note

`backend/pipeline.py` is intentionally a threshold/local-maxima + nearest-neighbor linking stub that makes the web product testable end to end. It is not the HOCT notebook pipeline and must not be presented as a validated biological detector or tracker. The web architecture is designed so a stronger pipeline can replace the stub behind the same `load_volume()` and `run_pipeline()` interfaces.

## Not claimed

- No detection recall, Edge Jaccard, Division Jaccard, or competition score.
- No production-scale job queue, database, authentication, or formal security audit.
- No claim that the Docker or E2E test passed in every environment.
