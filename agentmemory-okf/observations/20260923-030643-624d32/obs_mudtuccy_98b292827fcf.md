---
type: FileRead
title: browser_tool_session.py: session creation precedence and cloud fallback
description: Read lines 230-350 of the browser session module covering Lightpanda, CDP, cloud, and local sessions
resource: agentmemory://observation/obs_mudtuccy_98b292827fcf
tags: ["browser session management", "CDP (Chrome DevTools Protocol)", "Lightpanda", "cloud provider fallback", "degraded mode observability", "session initialization precedence", "local sidecar browser", "URL sanitization for logs", "fileread"]
timestamp: 2026-09-23T08:14:25.039662+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

The read inspected the browser session factory logic in tools/browser_tool_session.py, which decides how a browser session is provisioned for a task. It shows a clear precedence chain (CDP override, then local sidecar, then cloud, then local) plus a degraded-mode fallback to local Chromium when a cloud provider fails, carrying observability metadata about the fallback. Local Lightpanda sessions are tracked so dead `lightpanda serve` processes can be detected and recycled.

## Facts
- _local session via Lightpanda spawns `lightpanda serve` with block_private_networks enabled unless the backend is cloud-local; stores cdp_url on the session record with features {"local": True, "lightpanda": True}.
- _local_backend_process_dead checks features.lightpanda on the session and returns True if get_server(session_name) is None or not alive.
- _create_cdp_session creates a session record with kind "cdp", the user-supplied cdp_url, and features {"cdp_override": True}.
- _create_cloud_session_or_fallback calls provider.create_session(task_id), validates the returned dict, and resolves cdp_url through _cdp._resolve_cdp_override since some providers return HTTP discovery URLs instead of websockets.
- On cloud failure it falls back to _create_local_session and marks the session degraded with fallback_from_cloud=True, fallback_reason, and fallback_provider; raises RuntimeError if the local fallback also fails.
- _create_session_for_key runs outside the lock and applies precedence: CDP override > hybrid local sidecar (never real-profile) > cloud > local.
- force_local skips CDP override and cloud, creating a local session with allow_real_profile=False.
- Logging sanitizes CDP URLs via _bt._sanitize_url_for_logs before writing to logs.

## Concepts
- browser session management
- CDP (Chrome DevTools Protocol)
- Lightpanda
- cloud provider fallback
- degraded mode observability
- session initialization precedence
- local sidecar browser
- URL sanitization for logs

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_tool_session.py`

_Importance: 5 · Confidence: 1_
