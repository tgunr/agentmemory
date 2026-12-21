---
type: Search
title: Grep imgtagplus fork: server.py, metadata.py, cli.py internals
description: Located path-validation, sidecar, job-status, and cli serve implementations in the forked repo
resource: agentmemory://observation/obs_muqio0ze_21f85dc956fa
tags: ["FastAPI HTTPException validation", "JSON sidecar metadata", "background job status tracking", "job locking / thread safety", "CLI subcommand parsing (argparse)", "uvicorn server launch", "图片标注服务", "search"]
timestamp: 2026-10-02T05:22:34.871827+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Grepped the forked imgtagplus codebase to confirm the existing implementations of image-path validation, JSON sidecar read/write, job status tracking, and the CLI serve command. The server-side helpers and sidecar suffix conventions were found, while the CLI ``serve`` command pattern did not appear in the captured output, indicating either a different CLI structure or an uncompleted prior grab.

## Facts
- imgtagplus/server.py:328 defines `_require_image_file(path: str | None) -> Path`; raises HTTPException 400 if path empty, 404 if not exists/is_file, else returns resolved Path
- imgtagplus/server.py:338 defines `_load_tag_state(image_path: Path) -> dict` which reads the sidecar applying stale-content rules
- imgtagplus/metadata.py:199 defines `TAG_SIDECAR_SUFFIX = ".imgtagplus.json"`
- Sidecar naming rule (metadata.py:218): `photo.png` -> `photo.png.imgtagplus.json` in same directory, built as `base_dir / f"{image_path.name}{TAG_SIDECAR_SUFFIX}"`
- imgtagplus/metadata.py:235 `read_tag_sidecar(image_path, output_dir=None)`; :257 `write_tag_sidecar`
- server.py:100 `_mark_job_started()` sets `_job_started_at`, `_job_started_monotonic`, clears `_last_job_runtime_seconds`, returns ISO timestamp; guards with `_job_state_lock`
- server.py:111 `_current_runtime_seconds()` returns active job runtime in whole seconds
- server.py:543 GET `/api/status` -> `get_status()` returns `_job_status_payload()`
- server.py:549 POST `/api/stop` -> `stop_job()`; raises 409 if `_job_lock` not locked; uses `_stop_requested` param global
- Grep for `"serve"` / `add_parser("serve"` / `cmd_serve` / `uvicorn.run` in imgtagplus/cli.py returned no matches in this command's output

## Concepts
- FastAPI HTTPException validation
- JSON sidecar metadata
- background job status tracking
- job locking / thread safety
- CLI subcommand parsing (argparse)
- uvicorn server launch
- 图片标注服务

## Files
- `imgtagplus/server.py`
- `imgtagplus/metadata.py`
- `imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
