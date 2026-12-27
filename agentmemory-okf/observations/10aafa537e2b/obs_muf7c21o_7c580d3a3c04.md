---
type: CommandRun
title: Terminal skills discovered in Hermes directory
description: Searched /Users/davec/.hermes for terminal-related skill directories
resource: agentmemory://observation/obs_muf7c21o_7c580d3a3c04
tags: ["terminal tool selection", "skill discovery", "hermes skills directory", "commandrun"]
timestamp: 2026-09-24T07:19:52.664354+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

A terminal command searched the Hermes skills directory for terminal-related entries. It found three matches: terminal-tool-selection, skills/configuration/hermes-ssh-terminal, and skills/terminal-tool-selection. The search completed successfully with exit code 0.

## Facts
- Command: cd /Users/davec/.hermes && ls skills 2>/dev/null | grep -i terminal; find skills agents -maxdepth 2 -iname "*terminal*" 2>/dev/null | head -5
- Found: terminal-tool-selection
- Found: skills/configuration/hermes-ssh-terminal
- Found: skills/terminal-tool-selection
- Exit code: 0, no errors
- Working directory: /Users/davec/.hermes

## Concepts
- terminal tool selection
- skill discovery
- hermes skills directory

## Files
- `/Users/davec/.hermes/skills/terminal-tool-selection`
- `/Users/davec/.hermes/skills/configuration/hermes-ssh-terminal`

_Importance: 3 · Confidence: 1_
