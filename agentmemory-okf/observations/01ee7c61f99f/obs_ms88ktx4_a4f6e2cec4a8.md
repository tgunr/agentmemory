---
type: CommandRun
title: Reverted mistaken ai/projects.db insert and verified WebUI project sources
description: Inspected WebUI projects.json, PROJECTS_FILE derivation, and restored ai/projects.db from backup
resource: agentmemory://observation/obs_ms88ktx4_a4f6e2cec4a8
tags: ["WebUI projects.json", "SQLite projects database", "profile config", "backup restore rollback", "commandrun"]
timestamp: 2026-07-31T01:00:53.741162+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 5
confidence: 1
---
# Summary

The command confirmed that WebUI's real sidebar comes from ~/.hermes/webui/projects.json rather than the SQLite projects database. It reverted an erroneous insert into the AI profile's projects.db using a backup and verified the resulting rows. This matters for keeping project configuration consistent between profiles and the WebUI.

## Facts
- WebUI sidebar is sourced from ~/.hermes/webui/projects.json containing 4 projects: Hired Work (bfb02bfdaf8a, personal), USPIS (92d0df494745, cc), 3D (e03e85693131, shop), UV (7023dd3b2f22, cc).
- PROJECTS_FILE is imported from api.config in /Users/davec/hermes-webui/api/models.py, alongside SESSION_DIR, SESSION_INDEX_FILE, SESSIONS, SESSIONS_MAX, LOCK, STREAMS, STREAMS_LOCK, DEFAULT_WORKSPACE, DEFAULT_MODEL, HOME, and related helpers.
- Restored /tmp/ai-projects-db-before-edit.db over ~/.hermes/profiles/ai/projects.db to undo a mistaken insert.
- Verified ai/projects.db now contains agentmemory -> /Volumes/AI/agentmemory, EXO -> /Volumes/AI/exo, Hermes -> /Users/davec/.hermes, MCP -> /Users/davec/.hermes/profiles/ai/workspace/mcp, Ollama -> /Volumes/AI/ollama, Comfy -> /Volumes/AI/Comfy; the AI parent entry is gone.

## Concepts
- WebUI projects.json
- SQLite projects database
- profile config
- backup restore rollback

## Files
- `~/.hermes/webui/projects.json`
- `/Users/davec/hermes-webui/api/models.py`
- `~/.hermes/profiles/ai/projects.db`
- `/tmp/ai-projects-db-before-edit.db`

_Importance: 5 · Confidence: 1_
