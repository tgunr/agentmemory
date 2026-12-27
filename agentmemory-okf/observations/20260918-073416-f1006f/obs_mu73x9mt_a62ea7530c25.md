---
type: Observation
title: Viewed shell-command-patterns skill documentation
description: skill_view for devops/shell-command-patterns
resource: agentmemory://observation/obs_mu73x9mt_a62ea7530c25
tags: ["shell command blocklist recovery", "inline command parser limits", "cross-call shell state", "/tmp script execution", "observation"]
timestamp: 2026-09-18T15:22:14.314285+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

The agent retrieved the shell-command-patterns skill via skill_view. The document explains how to recover from terminal hardline blocklist rejections by writing scripts to /tmp and executing them via bash, warns that shell variables do not persist across terminal calls, and recommends /tmp scripts for multi-line commands to avoid parser limits.

## Facts
- Skill name: shell-command-patterns; path: devops/shell-command-patterns/SKILL.md
- Skill directory: /Users/davec/.hermes/skills/devops/shell-command-patterns
- Terminal hardline blocklist rejects oversized or unparseable inline commands like heredocs and giant one-liners
- Blocklist recovery: write command to a file (e.g., /tmp/diag.sh) then run with terminal(command="bash /tmp/diag.sh")
- Each terminal call runs in a fresh shell; shell variables do not persist across calls
- Preference: write non-trivial shell sequences to /tmp/*.sh files instead of inline payloads
- Bash syntax pitfall: redirect cannot hang off a for-list (for f in a b 2>/dev/null; do)

## Concepts
- shell command blocklist recovery
- inline command parser limits
- cross-call shell state
- /tmp script execution

## Files
- `devops/shell-command-patterns/SKILL.md`

_Importance: 4 · Confidence: 1_
