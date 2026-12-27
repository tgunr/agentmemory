---
type: CommandRun
title: Inspected imgtagplus source: write_xmp, tag_image, dependencies, CLI args
description: Project at /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_mupwh0v2_da852dba7810
tags: ["XMP sidecar metadata writing", "image tagging with CLIP embeddings", "confidence thresholding and max_tags capping", "argparse CLI parser", "Python package dependencies (pyproject.toml, requirements files)", "commandrun"]
timestamp: 2026-10-01T19:01:16.569898+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Grep was used to extract key function signatures and project configuration from the imgtagplus-fork repository. This reveals the XMP sidecar writing API, the image tagging method with confidence thresholding and tag capping, the Python/package dependencies (including ONNX Runtime, PyTorch, Transformers, and FastAPI), and the CLI argument structure for threshold and max_tags.

## Facts
- write_xmp in imgtagplus/metadata.py line 32: signature (image_path: Path, tags: Sequence[str], output_dir: Path | None = None, overwrite: bool = False) -> Path, writes/merges XMP sidecar into dc:subject
- tag_image in imgtagplus/tagger.py line 240: signature (self, image_path: Path, tags: list[str], threshold: float = 0.25, max_tags: int = 20) -> list[tuple[str, float]], returns tag/score tuples sorted by descending confidence, filtered by threshold, capped at max_tags
- requirements-full.txt includes: optimum[onnxruntime]>=0.109.0, torch>=2.1.0, transformers>=4.44.2<6.0.0, einops>=0.7.0, timm>=0.9.12 (plus -r requirements-clip.txt)
- pyproject.toml dependencies: onnxruntime>=1.16.0, Pillow>=10.0.0, numpy>=1.24.0, psutil>=5.9.0, huggingface-hub>=0.20.0, fastapi>=0.109.0, optimum[onnxruntime]>=0.109.0, uvicorn>=0.27.0, torch>=2.1.0, transformers>=4.44.2<6.0.0, einops>=0.7.0, timm>=0.9.12
- imgtagplus/cli.py line 217: build_parser() -> argparse.ArgumentParser; threshold default 0.25 (line 197), max_tags default 20 (line 198); CLI args include -t/--threshold

## Concepts
- XMP sidecar metadata writing
- image tagging with CLIP embeddings
- confidence thresholding and max_tags capping
- argparse CLI parser
- Python package dependencies (pyproject.toml, requirements files)

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/requirements-full.txt`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml`

_Importance: 5 · Confidence: 1_
