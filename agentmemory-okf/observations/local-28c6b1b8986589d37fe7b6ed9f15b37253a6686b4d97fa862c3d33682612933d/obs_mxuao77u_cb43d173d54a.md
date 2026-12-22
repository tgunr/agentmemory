---
type: CommandRun
title: Inspected API server error helpers and resolveHermesOpenPath usages
description: Ran sed and grep in ~/.hermes/hermes-agent to review error handling and desktop path resolution
resource: agentmemory://observation/obs_mxuao77u_cb43d173d54a
tags: ["OpenAI-style error envelope", "resolveHermesOpenPath", "HermesOpenTarget", "desktop native notifications activation", "commandrun"]
timestamp: 2026-12-19T10:48:57.738989+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

Reviewed OpenAI-compatible error response helpers in the gateway API server and located all non-test usages of resolveHermesOpenPath in the desktop app, including its definition in hermes-open-target.ts and consumption in native-notifications.ts for activation path resolution.

## Facts
- Command executed: sed lines 705-725 of gateway/platforms/api_server.py, then grep for resolveHermesOpenPath in apps/desktop/src TypeScript files excluding tests
- api_server.py lines 705-725 contain OpenAI-style error envelope helpers: _openai_error, _error_response, _invalid_request, plus _redact_api_error_text usage
- resolveHermesOpenPath is defined in apps/desktop/src/lib/hermes-open-target.ts at line 124
- resolveHermesOpenPath is called within hermes-open-target.ts at lines 164 and 171
- resolveHermesOpenPath is imported and used in apps/desktop/src/store/native-notifications.ts at lines 5 and 494
- Command exit code was 0 with no error

## Concepts
- OpenAI-style error envelope
- resolveHermesOpenPath
- HermesOpenTarget
- desktop native notifications activation

## Files
- `gateway/platforms/api_server.py`
- `apps/desktop/src/lib/hermes-open-target.ts`
- `apps/desktop/src/store/native-notifications.ts`

_Importance: 4 · Confidence: 1_
