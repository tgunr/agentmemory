---
type: file_edit
title: Update Slash Command Dispatch Pitfalls documentation
description: Adding guidance on argument expansion limits
resource: agentmemory://observation/obs_mt9yruyg_351052e9a6dc
tags: ["argument expansion", "slash command dispatch", "positional arguments", "shell substitution", "file_edit"]
timestamp: 2026-08-26T10:41:40.208996+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

Updated the SKILL.md documentation for the hermes-slash-command-dispatch skill to include a critical warning about argument expansion. This prevents users from misconfiguring multi-arg commands like /session-transfer by attempting to use $2 or $3.

## Facts
- The dispatcher only expands $1 and $@ positional arguments.
- Using $2 or $3 in configurations results in literal passing rather than expansion.
- Multi-argument slash commands should use "$@" to ensure correct behavior.

## Concepts
- argument expansion
- slash command dispatch
- positional arguments
- shell substitution

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 5 · Confidence: 1_
