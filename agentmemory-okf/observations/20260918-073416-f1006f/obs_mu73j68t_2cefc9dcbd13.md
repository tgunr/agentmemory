---
type: CommandRun
title: Hermes AgentMemory session API patterns discovered
description: grep results from SKILL.md showing session/start, session/end, session/update usage
resource: agentmemory://observation/obs_mu73j68t_2cefc9dcbd13
tags: ["Hermes AgentMemory session API", "session/start session/end session/update", "agent memory integration", "commandrun"]
timestamp: 2026-09-18T15:11:16.827600+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Grep of SKILL.md revealed the Hermes AgentMemory session lifecycle API: sessions must be registered via POST /session/start with a title before observations, or they become orphaned and invisible in the UI on port 3113. Stale active sessions can be closed via POST /session/end, but the current live session must never be ended. The output also confirms no okf-mirror integration exists in the skills directory.

## Facts
- Hermes TUI generates custom session IDs (YYYYMMDD_HHMMSS_hash) that must be registered via POST /agentmemory/session/start before observations, otherwise they are orphaned and won't appear in UI viewer (port 3113)
- session/start payload requires session ID + metadata; title stored via payload["title"] = title
- POST /agentmemory/session/start returns HTTP 200 with fallback secret when env var UNSET; health check exits 0 only when session/start + observe returns 200/201 (no 401)
- Plugin edits require agent reload (quit/reopen desktop app or restart gateway) to take effect; validation covers on-disk module + live API only
- Sessions missing in UI are caused by not registering before observation; fix via /session/start
- Generic session names result from missing title at session/start or historical rows before api::session::update (2026-07-21); fix via POST /session/update {sessionId, title} + rebuild/restart if route missing; backfill script available
- 110+ sessions stuck status: active because nothing fires session-end; close stale via POST /agentmemory/session/end {"sessionId":"<id>"}; never close current live session; idempotent and safe
- No okf-mirror/okf_bridge/mirror-okf references found in agentmemory-hermes-integration directory

## Concepts
- Hermes AgentMemory session API
- session/start session/end session/update
- agent memory integration

## Files
- `~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 5 · Confidence: 1_
