---
type: Error
title: Patch refused: classify skill not curator-managed
description: skill_manage patch action rejected for user-owned skill
resource: agentmemory://observation/obs_mtf4p1vw_aa60558e07bb
tags: ["skill curation", "curator adoption", "MCP reload", "error"]
timestamp: 2026-08-30T01:26:17.793195+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A background curator attempted to patch the user-owned "classify" skill's MCP reload instructions but the operation was refused because the skill is not curator-managed. The patch must be re-attempted after adopting the skill via `hermes curator adopt classify`.

## Facts
- Tool: skill_manage with action=patch on skill "classify"
- Patch attempted to replace MCP reload instructions (hermes mcp reload → /reload-mcp now)
- Failure reason: skill is not curator-managed (created_by=None); user-owned skills off-limits to autonomous curation
- Remediation: run `hermes curator adopt classify` to opt the skill into curation

## Concepts
- skill curation
- curator adoption
- MCP reload

## Files
- `classify`

_Importance: 4 · Confidence: 1_
