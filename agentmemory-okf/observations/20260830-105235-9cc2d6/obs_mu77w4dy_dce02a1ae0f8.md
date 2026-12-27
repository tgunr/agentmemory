---
type: FileRead
title: Read apply-show skill definition from SKILL.md
description: Path: /Users/davec/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md
resource: agentmemory://observation/obs_mu77w4dy_dce02a1ae0f8
tags: ["Hermes skill definition", "/optimize suggestion preview", "read-only skill", "fileread"]
timestamp: 2026-09-18T17:13:19.411074+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

Read the SKILL.md file defining the /apply-show Hermes skill. The skill provides a safe read-only preview of the last /optimize suggestion by running optimize.py --last, without modifying config.yaml or any state. It is intended to be used before /apply to confirm changes.

## Facts
- Skill name: apply-show, version 1.0.0, author Hermes Agent, license MIT
- Description: Show the last /optimize suggestion (MCP enable/disable + model switch) without applying; safe read-only preview
- Implementation runs optimize.py --last to preview the saved suggestion
- Does not write to config.yaml or change any state
- Triggered when user asks to see the last /optimize suggestion, types /apply-show, or says "show me the last optimize"
- Recommended before running /apply to confirm the change
- File size: 569 bytes, 18 lines total

## Concepts
- Hermes skill definition
- /optimize suggestion preview
- read-only skill

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md`

_Importance: 2 · Confidence: 1_
