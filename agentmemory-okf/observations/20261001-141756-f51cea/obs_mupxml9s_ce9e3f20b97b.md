---
type: CommandRun
title: Git status and cli.py diff inspection in imgtagplus-fork
description: Working tree has broad uncommitted changes; sandbox/ffsa config appears removed from cli.py
resource: agentmemory://observation/obs_mupxml9s_ce9e3f20b97b
tags: ["git diff", "server config refactor", "sandbox removal", "vector tagging", "commandrun"]
timestamp: 2026-10-01T19:33:35.915943+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 5
confidence: 1
---
# Summary

The working tree contains widespread uncommitted modifications across docs, source, static assets, and tests. The cli.py diff indicates a refactor removing the ffsa and sandbox_dir server configuration knobs and their associated helper functions. This likely reflects a simplification of server config in favor of the new vector/CNC asset tagging workflow.

## Facts
- Repository: /Users/davec/Desktop/DXF/imgtagplus-fork
- Recent commits: 63aeb17 "feat(vector): tag SVG/DXF drawings via on-the-fly rasterization"; 2f735fc "design: category taxonomy and editable-tag contract for CNC/laser assets"
- Working tree modified: CONTRIBUTING.md, README.md, SPEC.md, docs/API.md, docs/ARCHITECTURE.md, docs/OPERATIONS.md, imgtagplus/cli.py, imgtagplus/server.py, imgtagplus/static/index.html, imgtagplus/static/main.js, imgtagplus/tui.py, tests/test_cli.py, tests/test_server_browse.py, tests/test_server_images.py, tests/test_server_tagging.py
- cli.py diff removes _normalize_server_config, _save_server_config, start_server_daemon parameters ffsa and sandbox_dir along with IMGTAGPLUS_SANDBOX_DIR env handling

## Concepts
- git diff
- server config refactor
- sandbox removal
- vector tagging

## Files
- `imgtagplus/cli.py`
- `imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
