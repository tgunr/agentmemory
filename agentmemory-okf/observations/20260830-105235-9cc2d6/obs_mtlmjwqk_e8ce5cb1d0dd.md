---
type: CommandRun
title: Check for autonomous-ai-agents skill directory
description: Verified existence of ~/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md
resource: agentmemory://observation/obs_mtlmjwqk_e8ce5cb1d0dd
tags: ["skill directory", "file existence check", "autonomous AI agents", "commandrun"]
timestamp: 2026-09-03T14:32:47.979055+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

A terminal command checked whether the autonomous-ai-agents skill markdown file exists at ~/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md. The fallback message "directory missing" was returned, indicating the skill directory or file is absent from the system. This suggests the skill is not installed or has a different structure than expected.

## Facts
- Command executed: ls -la ~/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md 2>/dev/null || echo "directory missing"
- Output: directory missing
- Exit code: 0, no error
- The path ~/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md does not exist

## Concepts
- skill directory
- file existence check
- autonomous AI agents

## Files
- `~/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md`

_Importance: 2 · Confidence: 1_
