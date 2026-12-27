---
type: CommandRun
title: Explored metadata sidecar functions and server imports
description: imgtagplus-fork project, terminal grep/sed inspection
resource: agentmemory://observation/obs_muq30gzt_d55276e0ecf9
tags: ["sidecar metadata", "atomic file write", "FastAPI server", "feedback artifact", "metadata sidecar", "commandrun"]
timestamp: 2026-10-01T22:04:21.639077+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

The command inspected imgtagplus/metadata.py to locate sidecar read/write/hash functions and printed their implementations. It confirmed write_tag_sidecar uses atomic temp-file-plus-os-replace writes with optional merge semantics, and read_tag_sidecar gracefully degrades to {} on missing or corrupt JSON. It also showed server.py is a FastAPI app using Server-Sent Events, and identified feedback-related functions in tags.py for applying user feedback during scans.

## Facts
- imgtagplus/metadata.py line 88: def sidecar_path_for_image(image_path, output_dir=None) -> Path
- imgtagplus/metadata.py line 193: def compute_file_hash(image_path) -> str
- imgtagplus/metadata.py line 202: def read_tag_sidecar(image_path, output_dir=None) -> dict[str, Any]
- imgtagplus/metadata.py line 224: def write_tag_sidecar(image_path, *, derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, file_hash, merge=True) -> Path
- write_tag_sidecar performs atomic read-modify-write via temp file + os.replace when merge=True
- read_tag_sidecar returns {} for missing, corrupt, or non-object sidecars and logs a warning
- imgtagplus/server.py is a FastAPI server with SSE log/progress mirroring for a web UI
- Feedback functions: imgtagplus/tags.py:487 build_feedback_artifact, tags.py:543 apply_feedback_at_scan

## Concepts
- sidecar metadata
- atomic file write
- FastAPI server
- feedback artifact
- metadata sidecar

## Files
- `imgtagplus/metadata.py`
- `imgtagplus/server.py`
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
