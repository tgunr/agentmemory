---
type: Observation
title: Failed skill patch: session-consolidation not curator-managed
description: skill_manage patch refused because created_by=None; user-owned skill
resource: agentmemory://observation/obs_mti6uaep_cf00b1bc6ecf
tags: ["skill management", "curator adoption", "Agent Memory API", "Hermes session write-back", "SessionDB", "observation"]
timestamp: 2026-09-01T04:49:39.885694+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 4
confidence: 1
---
# Summary

An autonomous curator attempted to patch the user-owned skill 'session-consolidation' to update documentation about Agent Memory API response shapes and Hermes session write-back procedures, but the patch was refused because the skill is not curator-managed. The system requires explicit adoption via `hermes curator adopt session-consolidation` before autonomous edits are permitted.

## Facts
- skill_manage action=patch on skill 'session-consolidation' was refused
- Error: autonomous curation blocked for user-owned skills (created_by=None)
- Required opt-in: run `hermes curator adopt session-consolidation`
- Attempted patch documented AM search response shape: {format, results: [{observation: {concepts[], facts[]}}], tokens_used, truncated}
- Attempted patch documented Hermes SessionDB API: create_session, append_message against ~/.hermes/state.db
- Reference file: references/hermes-session-writeback.md

## Concepts
- skill management
- curator adoption
- Agent Memory API
- Hermes session write-back
- SessionDB

## Files
- `references/hermes-session-writeback.md`

_Importance: 4 · Confidence: 1_
