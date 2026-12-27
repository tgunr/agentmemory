---
type: discovery
title: Bug: apply_classify doesn't disable servers lacking enabled key
description: Test revealed servers without "enabled" key stay enabled by default after apply
resource: agentmemory://observation/obs_mtf4ftne_0e01ad97d653
tags: ["apply_classify bug", "MCP server enable/disable default semantics", "missing enabled key handling", "discovery"]
timestamp: 2026-08-30T01:19:07.222681+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 8
confidence: 1
---
# Summary

A test of apply_classify.py's apply() exposed that when a server config lacks an "enabled" key, disabling it does not add enabled: false. Such servers default to enabled=True, so they remain active despite being excluded from the enabled set. Only servers that already had an enabled key get correctly flipped. The fix must ensure apply writes enabled: false (or removes) for servers lacking the key when disabling them.

## Facts
- Config servers: context7, canva, desktop-commander (no enabled key), agentmemory (enabled: true)
- Enabled set passed: {"context7"}
- apply planned 3 flips (canva, desktop-commander, agentmemory) but only wrote 1 flag
- Servers without prior "enabled" key (canva, desktop-commander) remained enabled=None, defaulting to enabled=True
- Only agentmemory (had enabled key) correctly became enabled=False
- missing_enabled set = {desktop-commander, canva}: servers needing flip but lacking the key

## Concepts
- apply_classify bug
- MCP server enable/disable default semantics
- missing enabled key handling

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 8 · Confidence: 1_
