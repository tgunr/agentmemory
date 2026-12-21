---
type: CommandRun
title: Inspect imgtagplus app, Tagger, and scanner APIs
description: Repo: imgtagplus-fork; grep function/class definitions
resource: agentmemory://observation/obs_muqitsst_41ddcb1bc751
tags: ["Python grep inspection", "image tagging", "feedback sidecar", "derived tag resolution", "tag embedding precomputation", "commandrun"]
timestamp: 2026-10-02T05:27:04.202632+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 2
confidence: 1
---
# Summary

Inspected module structure to locate tagging and feedback entry points. Confirmed scan feedback resolves stored derived tags through apply_feedback_at_scan, while Tagger exposes embedding precomputation and image tagging. This mapping informs the next code changes.

## Facts
- In imgtagplus/app.py, line 45 defines _refresh_scan_feedback(image_path: Path); its docstring says stored derived_tags arrive via a feedback artifact and confirmed_by user overrides outrank a fresh derived guess.
- app.py line 66 reads sidecar.get("derived_tags") and line 70 calls apply_feedback_at_scan(feedback, derived); line 94 defines _tag_with and line 171 defines run(args, progress_callback).
- In imgtagplus/tagger.py, line 138 defines class Tagger; line 151 defines __init__(model_dir: Path | None = None, accelerator: str | None = None); line 192 defines precompute_tag_embeddings(tags); line 240 defines tag_image.
- In imgtagplus/scanner.py, line 24 defines scan(input_path: Path, recursive: bool = False) -> list[Path].

## Concepts
- Python grep inspection
- image tagging
- feedback sidecar
- derived tag resolution
- tag embedding precomputation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/scanner.py`

_Importance: 2 · Confidence: 1_
