---
type: CommandRun
title: List test blocks in session-context.test.ts
description: grep output for describe/it blocks in desktop app store test
resource: agentmemory://observation/obs_muo3i3xv_2a183686e4a0
tags: ["unit testing", "test file structure", "session context", "project switching", "commandrun"]
timestamp: 2026-09-30T12:42:32.176957+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 3
confidence: 1
---
# Summary

A terminal command searched the session-context test file for test structure markers, revealing two describe blocks and multiple it() test cases covering project switching, session context state, and legacy topology fallback behavior.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/store/session-context.test.ts
- describe('$sessionContext') at line 48
- describe('switchProject') at line 151
- Tests cover safe degradation, gateway/profile/project exposure, legacy remoteHost fallback, loading/rpc states, project routing, newSession pass-through, Home bucket allowance, rejection of unknown/empty projects, and missing projects RPC surface

## Concepts
- unit testing
- test file structure
- session context
- project switching

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session-context.test.ts`

_Importance: 3 · Confidence: 1_
