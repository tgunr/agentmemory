---
type: FileRead
title: Read Hermes Desktop AGENTS.md engineering guide
description: ~/.hermes/hermes-agent/apps/desktop/AGENTS.md
resource: agentmemory://observation/obs_mufmpwu5_ee9b2a38fbf4
tags: ["state authority", "session identity", "Electron renderer backend seams", "profile rename migration", "fileread"]
timestamp: 2026-09-24T14:30:33.335424+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

Read the Desktop Engineering Guide, which establishes architectural invariants for Hermes Desktop including clean seams between Electron/renderer/backend, state-by-authority rules, multi-identity session handling, and durable message guarantees at send. This context matters because any desktop changes must respect these boundaries and identity mappings.

## Facts
- File read: ~/.hermes/hermes-agent/apps/desktop/AGENTS.md, limit 120, offset 1
- Guide defines three authoritative parties: Electron (machine/process/native bridge), renderer (experience/presentation/Ephemeral state), agent backend (sessions/tools/model/streaming)
- State authority principle: state lives with who is allowed to be right; shared renderer state in small feature-owned stores, server data in query layer, interaction detail in components, hot coordination in refs
- Persisted state keys must declare scope (global, connection, profile, session, project, window) to prevent cross-profile bleeding
- Session identity has multiple forms: durable/stable identity for navigation/persistence, runtime identity for streaming, lineage root for outliving compression
- Durable message guarantee (#111868): prompt.submit writes session row AND user row before agent build; turn adopts row via _adopt_submit_user_row → agent._pending_cli_user_message
- Renderer state keyed by profile name follows profile rename via migrateTilesForProfile(old, new)

## Concepts
- state authority
- session identity
- Electron renderer backend seams
- profile rename migration

## Files
- `~/.hermes/hermes-agent/apps/desktop/AGENTS.md`

_Importance: 4 · Confidence: 1_
