---
type: CommandRun
title: Git history and code inspection for feedback/tag rescan logic
description: imgtagplus-fork repo status, recent commits, test files, and app.py grep results
resource: agentmemory://observation/obs_muqmdgga_47ff675762ce
tags: ["tag feedback persistence", "derived_tags rescan precedence", "imgtagplus tag CRUD", "commandrun"]
timestamp: 2026-10-02T07:06:20.168134+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Ran a combined git/status/log/ls/grep command to inspect the imgtagplus-fork repository. The output confirms recent work on tag CRUD, feedback persistence, and rescan precedence logic, and locates the key functions apply_feedback_at_scan and _refresh_scan_feedback in app.py along with the derived_tags handling pattern.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Latest commit: 34fec06 fix(feedback): keep user-confirmed tags at top precedence on rescan; add classification docs
- Previous commits: 44d8d12 fix(tags): repair tag CRUD + feedback persistence and add its test suite; d2bf600 wip: checkpoint tag-CRUD/persistence work + in-flight sibling changes
- Tests directory contains: conftest.py, fixtures/, test_app_runtime.py, test_cli.py, test_converter.py, test_metadata.py, test_profiler.py, test_scanner.py, test_server_browse.py, test_server_images.py, test_server_tagging.py, test_tag_crud.py, test_tagger_cache.py, test_vlm.py
- app.py line 38 imports apply_feedback_at_scan
- app.py line 46 defines _refresh_scan_feedback(image_path: Path) -> None
- app.py lines 51, 58 document that derived_tags persist through feedback artifact and must never be promoted into user_tags
- app.py line 88 retrieves derived from sidecar.get("derived_tags") or {}
- app.py line 91 calls resolved = apply_feedback_at_scan(feedback, derived)
- app.py line 359 calls _refresh_scan_feedback(img_path)

## Concepts
- tag feedback persistence
- derived_tags rescan precedence
- imgtagplus tag CRUD

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
