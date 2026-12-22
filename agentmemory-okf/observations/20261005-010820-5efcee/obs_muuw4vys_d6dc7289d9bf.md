---
type: Observation
title: shell-command-patterns skill viewed
description: skill_view tool retrieved SKILL.md documentation
resource: agentmemory://observation/obs_muuw4vys_d6dc7289d9bf
tags: ["shell-command-patterns", "terminal hardline blocklist", "write script to file then execute with bash", "cross-call shell state", "observation"]
timestamp: 2026-10-05T06:50:41.234612+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 3
confidence: 1
---
# Summary

The agent viewed the shell-command-patterns skill, which documents the terminal tool's hardline blocklist and the reliable recovery path of writing commands to /tmp/*.sh files and executing them via bash. It also covers cross-call shell state pitfalls where variables do not persist, and a bash syntax error with redirects on for-lists.

## Facts
- Skill name: shell-command-patterns
- Path: devops/shell-command-patterns/SKILL.md at /Users/davec/.hermes/skills/devops/shell-command-patterns
- Readiness status: available; description: "Hardline blocklist? Write cmd to a file, run with bash."
- Terminal hardline blocklist rejects oversized or malformed inline command payloads (heredocs, giant one-liners)
- Recovery: write exact command to a file (e.g., /tmp/diag.sh) then run with terminal(command="bash /tmp/diag.sh")
- Each terminal call runs in a fresh shell; variables do not persist across calls
- Bash syntax pitfall: redirect cannot hang off a for-list (for f in a b 2>/dev/null; do)

## Concepts
- shell-command-patterns
- terminal hardline blocklist
- write script to file then execute with bash
- cross-call shell state

## Files
- `/Users/davec/.hermes/skills/devops/shell-command-patterns/SKILL.md`

_Importance: 3 · Confidence: 1_
