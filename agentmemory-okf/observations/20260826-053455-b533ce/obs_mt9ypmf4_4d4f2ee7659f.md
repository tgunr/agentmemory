---
type: Search
title: Found session-transfer quick command definition in Hermes skills
description: Searched /Users/davec/.hermes for session-transfer command pattern with $1 $2 $3 arguments
resource: agentmemory://observation/obs_mt9ypmf4_4d4f2ee7659f
tags: ["session-transfer", "quick command integration", "YAML command configuration", "Hermes skills", "search"]
timestamp: 2026-08-26T10:39:55.837938+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 3
confidence: 1
---
# Summary

A file search was performed in the Hermes configuration directory to locate the session-transfer quick command definition. The search found a YAML reference file defining session-transfer as an exec-type quick command that invokes a Python transfer script with three positional arguments ($1, $2, $3). This confirms the command wiring pattern used for session transfer operations in the Hermes skills system.

## Facts
- Tool used: search_files on path /Users/davec/.hermes with pattern matching session-transfer command definition
- Match found in /Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md at line 10
- Command: python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py $1 $2 $3
- Command type: exec, defined under quick_commands.session-transfer in YAML
- Total count reported: 8 matches; multiline regex mode (-U) enabled automatically due to \n in pattern

## Concepts
- session-transfer
- quick command integration
- YAML command configuration
- Hermes skills

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 3 · Confidence: 1_
