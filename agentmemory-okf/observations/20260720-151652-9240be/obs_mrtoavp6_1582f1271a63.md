---
type: Search
title: Search upstream and LLM timeout handling in agentmemory
description: Searched /Volumes/AI/agentmemory/src for upstream timeout, AbortSignal.timeout, and LLM_TIMEOUT patterns
resource: agentmemory://observation/obs_mrtoavp6_1582f1271a63
tags: ["AbortSignal.timeout", "LLM timeout configuration", "upstream timeout handling", "fetch timeout defaults", "agentmemory hooks", "environment variables", "search"]
timestamp: 2026-07-20T20:24:30.710551+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

The search mapped how agentmemory handles upstream and LLM timeouts across the viewer server, CLI, MCP proxy, providers, hooks, and mesh functions. Most paths enforce fetch timeouts with AbortSignal.timeout, while the provider layer exposes AGENTMEMORY_LLM_TIMEOUT_MS and the viewer returns a 504 upstream timeout error. This is useful for auditing timeout defaults, precedence, and potential failure behavior.

## Facts
- Search pattern matched 42 occurrences across 19 files under /Volumes/AI/agentmemory/src.
- src/viewer/server.ts line 455 returns JSON HTTP 504 with error text "upstream timeout".
- src/cli.ts uses AbortSignal.timeout at lines 282 with 1000, 355 with 2000, 366 with 2000, 1376 with timeoutMs, 1585 with timeoutMs, 2017 with timeoutMs, 2035 with timeoutMs, 2077 with 5000, 2705 with 2000, and 2741 with 120_000.
- src/mcp/rest-proxy.ts line 75 uses AbortSignal.timeout with timeoutMs and line 147 uses AbortSignal.timeout with CALL_TIMEOUT_MS.
- src/providers/_fetch.ts line 10 parses AGENTMEMORY_LLM_TIMEOUT_MS and defaults it to 60000.
- src/providers/openai.ts documents AGENTMEMORY_LLM_TIMEOUT_MS as a global outbound fetch timeout with a 60s default and precedence over provider-specific settings, referencing issue #446.
- src/providers/openai.ts line 120 reports that an OpenAI API request timed out and says to set OPENAI_TIMEOUT_MS or AGENTMEMORY_LLM_TIMEOUT_MS to raise the bound or check provider status; lines 157 and 164 read the global AGENTMEMORY_LLM_TIMEOUT_MS environment value.
- src/hooks/pre-tool-use.ts line 112 uses AbortSignal.timeout with 2000.
- src/hooks/post-tool-failure.ts line 61 uses AbortSignal.timeout with 3000.
- src/hooks/task-completed.ts line 55 uses AbortSignal.timeout with 2000.
- src/hooks/post-commit.ts line 91 uses AbortSignal.timeout with TIMEOUT_MS.
- src/hooks/subagent-start.ts line 60 uses AbortSignal.timeout with TIMEOUT_MS.
- src/hooks/session-end.ts uses AbortSignal.timeout at lines 39 with 30000, 47 with 60000, 54 with 120000, and 62 with 30000.
- src/hooks/prompt-submit.ts line 47 uses AbortSignal.timeout with 3000.
- src/hooks/subagent-stop.ts line 57 uses AbortSignal.timeout with 2000.
- src/hooks/post-tool-use.ts line 56 uses AbortSignal.timeout with 3000.
- src/hooks/pre-compact.ts uses AbortSignal.timeout at lines 43 and 55 with 5000.
- src/hooks/session-start.ts line 79 comments that AbortSignal.timeout caps the wait the event loop should block on, line 83 uses REGISTER_TIMEOUT_MS, and line 91 uses INJECT_TIMEOUT_MS.
- src/hooks/notification.ts line 57 uses AbortSignal.timeout with 2000.
- src/hooks/stop.ts line 46 uses AbortSignal.timeout with 120000 and line 53 uses AbortSignal.timeout with 5000.
- src/functions/mesh.ts uses AbortSignal.timeout with 30000 at lines 269 and 291.

## Concepts
- AbortSignal.timeout
- LLM timeout configuration
- upstream timeout handling
- fetch timeout defaults
- agentmemory hooks
- environment variables

## Files
- `/Volumes/AI/agentmemory/src/viewer/server.ts`
- `/Volumes/AI/agentmemory/src/cli.ts`
- `/Volumes/AI/agentmemory/src/mcp/rest-proxy.ts`
- `/Volumes/AI/agentmemory/src/providers/_fetch.ts`
- `/Volumes/AI/agentmemory/src/providers/openai.ts`
- `/Volumes/AI/agentmemory/src/hooks/pre-tool-use.ts`
- `/Volumes/AI/agentmemory/src/hooks/post-tool-failure.ts`
- `/Volumes/AI/agentmemory/src/hooks/task-completed.ts`
- `/Volumes/AI/agentmemory/src/hooks/post-commit.ts`
- `/Volumes/AI/agentmemory/src/hooks/subagent-start.ts`
- `/Volumes/AI/agentmemory/src/hooks/session-end.ts`
- `/Volumes/AI/agentmemory/src/hooks/prompt-submit.ts`
- `/Volumes/AI/agentmemory/src/hooks/subagent-stop.ts`
- `/Volumes/AI/agentmemory/src/hooks/post-tool-use.ts`
- `/Volumes/AI/agentmemory/src/hooks/pre-compact.ts`
- `/Volumes/AI/agentmemory/src/hooks/session-start.ts`
- `/Volumes/AI/agentmemory/src/hooks/notification.ts`
- `/Volumes/AI/agentmemory/src/hooks/stop.ts`
- `/Volumes/AI/agentmemory/src/functions/mesh.ts`

_Importance: 4 · Confidence: 1_
