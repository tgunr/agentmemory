---
type: Search
title: Retrieved shell-command-patterns skill documentation
description: skill_view tool fetched SKILL.md for shell command handling guidance
resource: agentmemory://observation/obs_muqjjzmm_a641a8d5c781
tags: ["shell command patterns", "hardline blocklist recovery", "terminal tool", "bash scripting", "/tmp scripts", "search"]
timestamp: 2026-10-02T05:47:26.107920+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

The skill_view tool retrieved the shell-command-patterns skill, which documents how to handle shell commands via the terminal tool. Key guidance includes recovering from hardline blocklist rejections by saving scripts to files and running them with bash, the pitfall that shell variables don't persist across terminal calls, and a preference for writing multi-line commands to /tmp/*.sh files instead of inline payloads.

## Facts
- Skill name: shell-command-patterns
- Path: devops/shell-command-patterns/SKILL.md
- Skill directory: /Users/davec/.hermes/skills/devops/shell-command-patterns
- Readiness status: available
- Hardline blocklist recovery: write command to file, then execute with bash
- Each terminal call runs in a fresh shell; variables do not persist across calls
- Preference: write non-trivial shell sequences to /tmp/*.sh files before executing
- Bash syntax error: redirect cannot hang off a for-list

## Concepts
- shell command patterns
- hardline blocklist recovery
- terminal tool
- bash scripting
- /tmp scripts

## Files
- `devops/shell-command-patterns/SKILL.md`

_Importance: 3 · Confidence: 1_
