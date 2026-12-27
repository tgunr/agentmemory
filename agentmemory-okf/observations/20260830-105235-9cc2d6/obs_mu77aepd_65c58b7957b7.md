---
type: discovery
title: Skill view: apply-show
description: Read-only preview of /apply-show skill
resource: agentmemory://observation/obs_mu77aepd_65c58b7957b7
tags: ["/apply-show", "/optimize suggestion preview", "read-only preview", "MCP enable/disable", "model switch", "discovery"]
timestamp: 2026-09-18T16:56:26.349588+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The user viewed the apply-show skill definition to understand its capabilities. The skill provides a safe read-only preview of the last /optimize suggestion before applying changes, allowing users to confirm MCP enable/disable and model switch modifications without side effects.

## Facts
- Skill name: apply-show, version 1.0.0, author: Hermes Agent, license: MIT
- Description: Show the last /optimize suggestion (MCP enable/disable + model switch) without applying. Safe read-only preview.
- Skill path: /Users/davec/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md
- Readiness status: available, setup not needed
- Runs `optimize.py --last` to preview the saved suggestion; does not write to config.yaml or change any state

## Concepts
- /apply-show
- /optimize suggestion preview
- read-only preview
- MCP enable/disable
- model switch

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md`

_Importance: 3 · Confidence: 1_
