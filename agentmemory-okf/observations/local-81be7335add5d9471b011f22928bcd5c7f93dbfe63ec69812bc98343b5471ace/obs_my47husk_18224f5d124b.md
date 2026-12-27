---
type: CommandRun
title: Localhost HTTP endpoint returns NOT_FOUND
description: Post-tool-call observation of a curl request to 127.0.0.1:3111
resource: agentmemory://observation/obs_my47husk_18224f5d124b
tags: ["HTTP health check", "localhost service probing", "NOT_FOUND response", "commandrun"]
timestamp: 2026-12-26T09:17:44.612972+00:00
source: agentmemory
session_id: local-81be7335add5d9471b011f22928bcd5c7f93dbfe63ec69812bc98343b5471ace
importance: 3
confidence: 1
---
# Summary

A curl request to http://127.0.0.1:3111/ completed successfully (HTTP exit 0, tool status ok) but returned a JSON NOT_FOUND error, indicating the local service is reachable yet does not serve the root path.

## Facts
- Command executed: curl -s -m 8 http://127.0.0.1:3111/ ; echo "EXIT=$?"
- Tool output body: {"error":{"code":"NOT_FOUND","message":"Not Found"}}EXIT=0
- Exit code: 0; tool status: ok; duration: 124 ms
- Task ID: cron:df2ba22a5941:207e61a4b49b49dca438600b0ffe7eb7; tool_call_id: call-e3d3f57b-07a0-4ec8-b0d9-2a9824ffd709
- Turn ID: local-81be7335add5d9471b011f22928bcd5c7f93dbfe63ec69812bc98343b5471ace:cron:df2ba22a5941:207e61a4b49b49dca438600b0ffe7eb7:7c969e54

## Concepts
- HTTP health check
- localhost service probing
- NOT_FOUND response

_Importance: 3 · Confidence: 1_
