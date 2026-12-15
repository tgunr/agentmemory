---
type: discovery
title: AgentMemory-Hermes Integration Rules
description: Technical requirements for session registration, secret resolution, and title sync
resource: agentmemory://observation/obs_mwtcp7w1_94ad47431d4f
tags: ["session registration", "secret resolution", "title synchronization", "runtime diagnostics", "discovery"]
timestamp: 2026-11-23T14:18:15.952458+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 7
confidence: 1
---
# Summary

Retrieved integration documentation for AgentMemory and Hermes. This outlines critical workflows for session lifecycle management, secret handling, and how title synchronization works between the two systems.

## Facts
- Secret Resolution: Must load AGENTMEMORY_SECRET from env or fallback to ~/.agentmemory/.env
- Session Registration: Sessions must be registered via POST /agentmemory/session/start before sending observations to avoid UI orphans
- Title Sync: Uses Hermes's ~/.hermes/state.db; updates via POST /agentmemory/session/update (requires rebuild/restart)
- Key Ports: AgentMemory UI on 3113
- Naming Convention: Use Hermes session title, or "Kego" (Kilo Code) as fallback

## Concepts
- session registration
- secret resolution
- title synchronization
- runtime diagnostics

## Files
- `~/.agentmemory/.env`
- `~/.hermes/state.db`
- `~/.agentmemory/dist/index.mjs`

_Importance: 7 · Confidence: 1_
