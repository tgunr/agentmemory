---
type: CommandRun
title: Read desktop-wait-budgets timeout constants
description: grep and sed revealed BACKEND_BOOT_WAIT_TIMEOUT_MS and related wait-timeout values
resource: agentmemory://observation/obs_mxm9n9tp_0d3ac6b8320f
tags: ["desktop-wait-budgets", "backend boot timeout", "wait timeouts (desktop)", "commandrun"]
timestamp: 2026-12-13T19:58:05.437915+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command grepped for BACKEND_BOOT_WAIT_TIMEOUT_MS and printed the first 40 lines of apps/shared/src/desktop-wait-budgets.ts. The file defines shared wait budgets that both Desktop main process and renderer import, ensuring consistent timeouts across boot, source switching, and cloud wake flows. This matters because mismatched timeouts cause the renderer to flip to "not connected" and re-drive boot while main is still mid-wait.

## Facts
- BACKEND_BOOT_WAIT_TIMEOUT_MS = 180_000 ms (3 minutes) at line 15 of apps/shared/src/desktop-wait-budgets.ts
- SOURCE_SWITCH_DIAL_TIMEOUT_MS = 135_000 ms, used for SSH source cold dial
- CLOUD_WAKE_TIMEOUT_MS = 120_000 ms, for scale-to-zero Hermes Cloud machine cold start
- Backend main-process spawn budget DEFAULT_BACKEND_READY_TIMEOUT_MS lives in electron/backend-health.ts
- Renderer boot await is in src/lib/with-timeout.ts; renderer must out-wait main or flips to "not connected" (#63454)
- SSH gateway attach deadline SSH_GATEWAY_CONNECT_DEADLINE_MS is in electron/ssh-gateway-attach.ts
- Cloud wake read in src/lib/browser-cloud-open.ts; Desktop dial/ticket mint in src/store/gateway.ts and electron/oauth-rest-request.ts
- Command exited 0 with no error

## Concepts
- desktop-wait-budgets
- backend boot timeout
- wait timeouts (desktop)

## Files
- `apps/shared/src/desktop-wait-budgets.ts`
- `electron/backend-health.ts`
- `src/lib/with-timeout.ts`
- `electron/ssh-gateway-attach.ts`
- `src/lib/browser-cloud-open.ts`
- `src/store/gateway.ts`
- `electron/oauth-rest-request.ts`

_Importance: 4 · Confidence: 1_
