# BioHub 3D Detection Research

This folder contains the research-side detection prototype that supports the broader BioCell project.

- `biohub_detection_architect.ipynb`: anisotropic 3D U-Net, lazy Zarr/GEFF loading, adaptive Gaussian targets, mixed-precision stability fixes, physical NMS, sub-voxel refinement, and 19-D HOCT feature export.
- `comparative_audit.pdf`: comparison of the original and corrected cell-tracking notebooks, including memory/runtime analysis and a validation roadmap.
- `project_presentation.pptx`: technical presentation of the detection/tracking workflow.
- `requirements.txt`: research-notebook dependencies.

## Verified evidence

- The notebook output records discovery of 199 paired training datasets.
- A 20-batch CUDA sanity run completed without NaNs after moving loss-critical operations to FP32 and adding gradient clipping.
- The audit records four example volumes processed in approximately 1,354.9 seconds, producing 118,748 nodes and 108,527 edges.
- Estimated retained segmentation memory was reduced from approximately 4.30 GiB to 0.78 GiB.

These are engineering results, not accuracy claims. Detection recall, Edge Jaccard, Division Jaccard, and an official competition score remain unverified.
