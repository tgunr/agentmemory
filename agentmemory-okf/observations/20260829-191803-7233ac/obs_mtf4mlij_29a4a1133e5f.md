---
type: CommandRun
title: apply_classify.py enables only context7 MCP server
description: Test run against /tmp/fakehome/config.yaml
resource: agentmemory://observation/obs_mtf4mlij_29a4a1133e5f
tags: ["MCP server config", "classify skill", "enabled flag toggling", "commandrun"]
timestamp: 2026-08-30T01:24:23.271350+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A classify apply run disabled all MCP servers except context7 by setting enabled: false on canva, desktop-commander, and agentmemory. Verification confirmed the flags persisted and context7 remains implicitly enabled.

## Facts
- Script /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py invoked with --enable context7 --apply
- Flipped canva, desktop-commander, agentmemory from enabled=True to enabled=False
- context7 left without explicit enabled key (enabled=None), effectively enabled
- 3 server flag(s) flipped; config written to /tmp/fakehome/config.yaml
- enabled: false inserted as first key under each disabled server block

## Concepts
- MCP server config
- classify skill
- enabled flag toggling

## Files
- `/tmp/fakehome/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
