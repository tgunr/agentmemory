---
type: FileRead
title: Read apply skill definition
description: Hermes apply skill documents applying last optimize suggestion
resource: agentmemory://observation/obs_mu77bnq7_0bfdd1371b1e
tags: ["skill definition", "optimize suggestion", "MCP configuration", "model switch", "fileread"]
timestamp: 2026-09-18T16:57:24.701195+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

The file defines the /apply skill, which applies the most recent /optimize suggestion by running optimize.py --apply-last. It modifies live configuration, including MCP server enablement and model selection, and must only be used with explicit user approval.

## Facts
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/apply/SKILL.md
- 18 lines, 617 bytes, not truncated
- Skill name: apply; version 1.0.0; license MIT
- Runs optimize.py --apply-last to apply saved suggestion
- Accepts stateful change enabling/disabling MCP servers and switching model
- Requires explicit user acceptance before running

## Concepts
- skill definition
- optimize suggestion
- MCP configuration
- model switch

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/apply/SKILL.md`

_Importance: 2 · Confidence: 1_
