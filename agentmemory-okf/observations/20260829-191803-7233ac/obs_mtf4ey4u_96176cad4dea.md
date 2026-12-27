---
type: discovery
title: Dry-run/apply mismatch in apply_classify.py
description: apply() planned 3 disables but only flipped 1 server flag
resource: agentmemory://observation/obs_mtf4ey4u_96176cad4dea
tags: ["MCP server enable/disable", "dry-run vs apply mismatch", "config.yaml mutation", "discovery"]
timestamp: 2026-08-30T01:18:26.378022+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 7
confidence: 1
---
# Summary

A test exercising apply_classify.apply() with a keep-set of {"context7"} revealed a discrepancy: the dry-run planned to disable 3 servers, but the actual apply only flipped 1 flag (agentmemory). Servers lacking an explicit enabled key (canva, desktop-commander) were planned for disabling in dry-run but not actually written, indicating dry-run and apply logic diverge for servers without an existing enabled field.

## Facts
- Module tested: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Test config had 4 MCP servers: context7, canva, desktop-commander, agentmemory; only agentmemory had explicit enabled: true
- Keep set passed: {"context7"}
- Dry-run planned disabling canva, desktop-commander, agentmemory (enabled=True -> enabled=False)
- Actual apply reported "1 server flag(s) flipped" and only agentmemory became enabled=False
- canva and desktop-commander remained without enabled key (enabled=None) after apply
- context7 remained enabled=None (kept, unchanged)
- Both runs returned rc=0

## Concepts
- MCP server enable/disable
- dry-run vs apply mismatch
- config.yaml mutation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 7 · Confidence: 1_
