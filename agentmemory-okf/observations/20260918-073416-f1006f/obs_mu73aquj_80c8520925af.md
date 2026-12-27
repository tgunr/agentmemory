---
type: FileRead
title: Read AgentMemory-Hermes integration skill rules
description: /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
resource: agentmemory://observation/obs_mu73aquj_80c8520925af
tags: ["AgentMemory Hermes integration", "session registration API", "secret resolution fallback", "runtime health diagnostics", "fileread"]
timestamp: 2026-09-18T15:04:43.624282+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

Read the first 50 lines of the AgentMemory Hermes Integration skill documentation, which defines rules for secret resolution, session registration, title syncing, runtime health diagnostics, and session migration. The file is truncated at line 50 of 90, so additional content remains unread. This documentation governs how the Hermes TUI integrates with the AgentMemory API and is essential for correct session and secret handling.

## Facts
- Skill name: agentmemory-hermes-integration; documents troubleshooting and rules for AgentMemory integration with Hermes Agent
- Secret resolution: plugins must load AGENTMEMORY_SECRET from os.environ first, then fall back to parsing ~/.agentmemory/.env, reporting a clear error if neither yields a value
- Session registration: custom session IDs (YYYYMMDD_HHMMSS_hash) must be explicitly registered via POST /agentmemory/session/start before sending observations, or they are orphaned and won't appear in the UI viewer on port 3113
- Title sync uses hermes config get/set agentmemory.title and agentmemory.title-new commands
- Live instance diagnostics: hermes mcp test, checking /tq8,/tq14,/tq27 for model health, and /agentmemory/liveness endpoint
- Session migration uses hermes session transfer <id> <profile> [project] and hermes config get agentmemory.session-id
- File is 90 lines total; output was truncated at line 50, hint suggests offset=51 to continue reading

## Concepts
- AgentMemory Hermes integration
- session registration API
- secret resolution fallback
- runtime health diagnostics

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`

_Importance: 4 · Confidence: 1_
