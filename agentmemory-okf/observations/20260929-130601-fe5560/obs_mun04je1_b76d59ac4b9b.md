---
type: Search
title: Located parseCommandDispatch references and slash.ts exec handling
description: Searched hermes-agent apps and inspected slash.ts command dispatch
resource: agentmemory://observation/obs_mun04je1_b76d59ac4b9b
tags: ["parseCommandDispatch", "slash command dispatch", "TypeScript", "SLASH_PARTS_RE", "exec plugin branching", "search"]
timestamp: 2026-09-29T18:20:13.991603+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A code search located six references to parseCommandDispatch across the hermes-agent apps, then a focused grep showed how slash.ts handles exec commands. The findings map the slash command dispatch path from consumer calls into exec/plugin handling.

## Facts
- grep -rln parseCommandDispatch /Users/davec/.hermes/hermes-agent/apps/ returned: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts, /Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.openrpc.json, /Users/davec/.hermes/hermes-agent/apps/shared/src/slash.test.ts, /Users/davec/.hermes/hermes-agent/apps/shared/src/index.ts, /Users/davec/.hermes/hermes-agent/apps/shared/src/slash.ts, and /Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.generated.ts.
- In /Users/davec/.hermes/hermes-agent/apps/shared/src/slash.ts line 33 comments identify every consumer as hermes_cli.commands.resolve_command and slash.exec.
- slash.ts line 36 uses const match = SLASH_PARTS_RE.exec(command.replace(/^\/+/, '')); line 43 defines type: 'exec' | 'plugin'; and line 96 has case 'exec':.

## Concepts
- parseCommandDispatch
- slash command dispatch
- TypeScript
- SLASH_PARTS_RE
- exec plugin branching

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.openrpc.json`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/slash.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/index.ts`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/slash.ts`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.generated.ts`

_Importance: 4 · Confidence: 1_
