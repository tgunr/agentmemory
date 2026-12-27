---
type: Error
title: Terminal command denied - non-whitelisted tool
description: Attempted to list local-model-providers directories under Hermes skills path
resource: agentmemory://observation/obs_msaxx0h0_9c062be5027d
tags: ["tool whitelist restriction", "background review denial", "error"]
timestamp: 2026-08-01T22:25:44.863473+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 2
confidence: 1
---
# Summary

A terminal command was run to inspect directories under /Users/davec/.hermes/profiles/ai/skills/autonomous-ai-agents/local-model-providers/, but the background review blocked it because terminal is not a whitelisted tool. Only memory/skill tools are allowed in this environment.

## Facts
- Command attempted: ls -la /Users/davec/.hermes/profiles/ai/skills/autonomous-ai-agents/local-model-providers/ plus references and templates subdirectories
- Error returned: Background review denied non-whitelisted tool: terminal. Only memory/skill tools are allowed.
- Terminal tool is not whitelisted; only memory/skill tools are permitted

## Concepts
- tool whitelist restriction
- background review denial

## Files
- `/Users/davec/.hermes/profiles/ai/skills/autonomous-ai-agents/local-model-providers/`

_Importance: 2 · Confidence: 1_
