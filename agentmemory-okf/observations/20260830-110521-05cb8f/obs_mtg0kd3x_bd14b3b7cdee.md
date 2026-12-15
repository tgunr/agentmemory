---
type: FileRead
title: Read AgentMemory Hermes Integration Rules
description: Reviewing integration logic for secrets, sessions, and title synchronization
resource: agentmemory://observation/obs_mtg0kd3x_bd14b3b7cdee
tags: ["secret resolution", "session registration", "title synchronization", "agentmemory-hermes-integration", "fileread"]
timestamp: 2026-08-30T16:18:26.777354+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The file contains technical rules and troubleshooting documentation for the integration between AgentMemory and the Hermes Agent. It details specific procedures for secret resolution, session management, and metadata synchronization to ensure proper observability in the UI.

## Facts
- Secrets: Must load AGENTMEMORY_SECRET from os.environ or fallback to ~/.agentmemory/.env
- Session Registration: Hermes TUI session IDs (YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start to avoid orphaned observations
- Title Sync: AgentMemory UI titles are synchronized by reading from ~/.hermes/state.db and including them in the session start payload
- UI Port: AgentMemory UI viewer runs on port 3113

## Concepts
- secret resolution
- session registration
- title synchronization
- agentmemory-hermes-integration

## Files
- `/Users/davec/.hermes/cache/spillover/chatcmpl-tool-aad18ae3664a442e.txt`

_Importance: 5 · Confidence: 1_
