---
type: Search
title: Search route/router patterns in Python files under /Users/davec
description: search_files on *.py with pattern "route|router\.py", limit 30, output_mode content
resource: agentmemory://observation/obs_mrxd9owv_4c596e90daa0
tags: ["aiohttp web.RouteTableDef", "ComfyUI API server", "route registration", "Python search patterns", "search"]
timestamp: 2026-07-23T10:26:44.188161+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 2
confidence: 1
---
# Summary

A content search for route/router patterns across Python files under /Users/davec returned 30 matches, almost all within the ComfyUI codebase. The results reveal how ComfyUI registers web routes (prompt_server.add_routes, custom route modules, and test helpers using aiohttp web.RouteTableDef), which is useful for tracing server API structure.

## Facts
- Search scope: /Users/davec, glob *.py, pattern "route|router\.py", limit 30, total_count 30
- /Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/main.py line 518 calls prompt_server.add_routes()
- /Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/nodes.py line 1829 defines route "/internal/files/output"
- Tests create aiohttp apps via web.RouteTableDef: model_manager_test.py (lines 22-24), custom_node_manager_test.py (lines 20-24, with ComfyUI-TestExtension1), user_manager_test.py (lines 24-26), system_user_endpoint_test.py (lines 43-45)
- /Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/tests-unit/jobs_cancel_test/jobs_cancel_test.py lines 149-150 registers POST /api/jobs/{job_id}/cancel and POST /api/jobs/cancel on app.router
- /Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/api_server/routes/internal/internal_routes.py is a top-level router for /internal/* with routes GET /logs, GET /logs/raw, PATCH /logs/subscribe, GET /folder_paths, GET /files/{directory_type}, added via self._app.add_routes(self.routes)
- /Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/comfy_api/latest/_io.py line 48-50 shows __init__ taking a route string and refresh/control_after_refresh params

## Concepts
- aiohttp web.RouteTableDef
- ComfyUI API server
- route registration
- Python search patterns

## Files
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/main.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/nodes.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/api_server/routes/internal/internal_routes.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/comfy_api/latest/_io.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/tests-unit/app_test/model_manager_test.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/tests-unit/app_test/custom_node_manager_test.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/tests-unit/jobs_cancel_test/jobs_cancel_test.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/tests-unit/prompt_server_test/user_manager_test.py`
- `/Users/davec/ComfyUI-Installs/ComfyUI/ComfyUI/tests-unit/prompt_server_test/system_user_endpoint_test.py`

_Importance: 2 · Confidence: 1_
