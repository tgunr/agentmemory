---
type: CommandRun
title: Reproduced and verified $1 substitution bug fix in quick_commands dispatch
description: Python terminal test comparing old literal $1 vs shlex.quote substitution
resource: agentmemory://observation/obs_mt32owtr_e606d941786a
tags: ["shell variable substitution", "shlex.quote", "quick_commands dispatch bug", "command injection prevention", "commandrun"]
timestamp: 2026-08-21T14:56:57.897536+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A Python script was run via terminal to reproduce the exact dispatch bug where $1 was not substituted in quick_commands exec. The old behavior left $1 literal, causing the shell to expand it to empty and optimize.py to fail with exit code 2. The new behavior substitutes $1 with shlex.quote(prompt), which succeeds with exit code 0 and returns model/provider/MCP server suggestions.

## Facts
- Old behavior passed literal "$1" to shell, which expanded to empty, causing optimize.py to exit with code 2 and print "No prompt. Usage: optimize.py \"your text\""
- New behavior replaces "$1" with shlex.quote(prompt) before shell execution, resulting in exit code 0 and successful model/provider suggestion output
- The test prompt requested building an app to glean sessions from davec@mac.com at abacus.ai using password AB222130ab!, with output to project "Abacus" under default profile and folder /Volumes/AI/Abacus
- Fixed command output included kilocode provider, kilo-auto/efficient model, tier 2, low cost, and desktop-commander MCP server suggestion with 0.80 confidence

## Concepts
- shell variable substitution
- shlex.quote
- quick_commands dispatch bug
- command injection prevention

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
