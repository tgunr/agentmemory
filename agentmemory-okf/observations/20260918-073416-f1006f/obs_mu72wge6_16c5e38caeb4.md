---
type: FileRead
title: Read AgentMemory Hermes Integration SKILL.md
description: /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
resource: agentmemory://observation/obs_mu72wge6_16c5e38caeb4
tags: ["AgentMemory Hermes Integration", "session registration", "secret resolution", "hermes CLI", "OKF index", "session migration", "Integración Hermes AgentMemory", "fileread"]
timestamp: 2026-09-18T14:53:36.890881+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

Read the SKILL.md file defining troubleshooting and rules for AgentMemory integration with Hermes Agent. The document establishes mandatory practices for secret loading with .env fallback, explicit session registration before observation submission, title synchronization via hermes config, live-instance health checks, and recovery procedures for missing sessions via OKF index and session transfer.

## Facts
- File contains 90 lines, 3187 bytes, not truncated
- Documentation covers 10 sections: Secret Resolution, Session Registration, Title Sync, Secret Resolution Advanced, Live Instance Runtime Health Diagnostics, Session Migration, Memory Consolidation, OKF Index Creation, AgentMemory 404s, Session Registration General
- Secret resolution checks os.environ first, falls back to ~/.agentmemory/.env parsing for AGENTMEMORY_SECRET
- Session registration requires POST /agentmemory/session/start before sending observations, or sessions are orphaned and won't appear in UI viewer on port 3113
- Quick reference lists hermes CLI commands: config get/set for session-id and title, hermes mcp test, hermes okf create/index, hermes session transfer
- Health diagnostics use hermes mcp test, /tq8,/tq14,/tq27 for model health, and /agentmemory/liveness endpoint

## Concepts
- AgentMemory Hermes Integration
- session registration
- secret resolution
- hermes CLI
- OKF index
- session migration
- Integración Hermes AgentMemory

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`

_Importance: 4 · Confidence: 1_
