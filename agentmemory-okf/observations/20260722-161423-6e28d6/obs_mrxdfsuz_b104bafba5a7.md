---
type: CommandRun
title: Grep reveals shell=True quoting bug in hermes-agent CLI router
description: Searched SKILL.md for router.py, shell, and subprocess references
resource: agentmemory://observation/obs_mrxdfsuz_b104bafba5a7
tags: ["shell=True", "CLI shell quoting", "router.py", "command injection risk", "commandrun"]
timestamp: 2026-07-23T10:31:29.239916+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 5
confidence: 1
---
# Summary

A grep of SKILL.md revealed that the hermes-agent CLI passes prompts with shell=True, causing special characters like quotes, dollar signs, and backticks to be mangled by the shell before router.py ever sees them. The router also spawns a fresh process on every /route invocation with no caching or state persistence, making it fragile for prompts with shell metacharacters.

## Facts
- SKILL.md line 123 shows usage: python3 scripts/router.py "your prompt"
- SKILL.md line 198 documents shared router path: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1"
- SKILL.md lines 202-206: CLI shell-quotes the prompt with shell=True; prompts containing ', $, backtick, or unbalanced " get mangled before router.py runs
- SKILL.md line 214: router shells out fresh on every /route call — no reload, no cache, no persistent state
- SKILL.md line 231: scripts/router.py prints REPROMPT: <original prompt>
- SKILL.md line 237: scripts/router.py is intended for command-line routing output for scripting or copy/paste

## Concepts
- shell=True
- CLI shell quoting
- router.py
- command injection risk

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
