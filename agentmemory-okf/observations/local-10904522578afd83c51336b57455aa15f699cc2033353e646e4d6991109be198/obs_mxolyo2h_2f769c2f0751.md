---
type: discovery
title: AgentMemory-Hermes Integration Rules
description: Technical specifications for AgentMemory and Hermes synchronization
resource: agentmemory://observation/obs_mxolyo2h_2f769c2f0751
tags: ["secret resolution", "session registration", "upstream sync", "state.db", "Kego", "discovery"]
timestamp: 2026-12-15T11:18:24.857757+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 7
confidence: 1
---
# Summary

The user retrieved the integration rules for AgentMemory and Hermes. These rules define critical workflows for secret management, session registration to prevent UI orphans, and the mechanism for syncing session titles from Hermes state databases.

## Facts
- Secret Resolution: Plugins must check os.environ for AGENTMEMORY_SECRET, falling back to ~/.agentmemory/.env.
- Session Registration: Custom session IDs (YYYYMMDD_HHMMSS_hash) must be registered via POST /agentmemory/session/start to avoid orphaned sessions.
- Title Sync: Titles are read from ~/.hermes/state.db and sent via /agentmemory/session/start or /agentmemory/session/update.
- API Route: api::session::update was fixed on 2026-07-21 and requires a rebuild (npm run build) to take effect.
- Naming Convention: Use current Hermes session title, or "Kego" (Kilo Code nickname) as a fallback.
- Key Ports: AgentMemory UI runs on port 3113.

## Concepts
- secret resolution
- session registration
- upstream sync
- state.db
- Kego

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `src/triggers/api.ts`
- `dist/index.mjs`

_Importance: 7 · Confidence: 1_
