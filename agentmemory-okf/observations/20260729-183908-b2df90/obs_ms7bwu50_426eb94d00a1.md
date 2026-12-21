---
type: Error
title: search_files blocked by background review policy
description: Non-whitelisted tool denied during background review
resource: agentmemory://observation/obs_ms7bwu50_426eb94d00a1
tags: ["tool whitelist policy", "background review guard", "search_files denial", "memory/skill tools only", "error"]
timestamp: 2026-07-30T09:46:26.575816+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 3
confidence: 1
---
# Summary

The agent attempted a file-content search for the pattern "left-right --count" under a github skill profile directory, but the background review guard rejected the call because only memory and skill tools are whitelisted in that context. The search produced no results, so the queried pattern was not located and the underlying goal remains unresolved. Future attempts in background-review context should use memory/skill tools or run the search in a whitelisted foreground context.

## Facts
- Tool: search_files, invoked by post_tool_call hook
- Search path: /Users/davec/.hermes/profiles/ai/skills/github/fo[REDACTED_SECRET] (redacted)
- Search pattern: "left-right --count"
- Error: "Background review denied non-whitelisted tool: search_files. Only memory/skill tools are allowed."
- Background review contexts are restricted to memory/skill tools only

## Concepts
- tool whitelist policy
- background review guard
- search_files denial
- memory/skill tools only

## Files
- `/Users/davec/.hermes/profiles/ai/skills/github/fo[REDACTED_SECRET]`

_Importance: 3 · Confidence: 1_
