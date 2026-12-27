---
type: CommandRun
title: grep inspected am.py CLI script structure
description: Searched /home/davec/.hermes/scripts/am.py for def/json/concepts/source patterns
resource: agentmemory://observation/obs_my1d1f0k_5d1e11ccca65
tags: ["Python CLI script", "agent memory API", "source tagging concepts", "grep source inspection", "commandrun"]
timestamp: 2026-12-24T09:29:36.836045+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 3
confidence: 1
---
# Summary

A terminal grep was run against /home/davec/.hermes/scripts/am.py to inspect its structure. The output revealed a Python CLI for agent memory operations with HTTP JSON functions and source-tagged concepts (kilo/hermes/am). The command completed successfully with no errors.

## Facts
- Tool: terminal; command: grep -n -E 'def |params|json|concepts|source' /home/davec/.hermes/scripts/am.py | head -50
- Exit code: 0; status: ok; no error
- File defines functions: load_secret, _post, _get, _as_text, _snippet, cmd_search, cmd_status, cmd_grep, cmd_remember, main
- Script uses json for HTTP request/response payloads to an agent memory API
- Concepts field determines source: kilo, hermes, or am; CLI --source flag accepts kilo|hermes
- Commands include search, status, grep, remember with source tagging

## Concepts
- Python CLI script
- agent memory API
- source tagging concepts
- grep source inspection

## Files
- `/home/davec/.hermes/scripts/am.py`

_Importance: 3 · Confidence: 1_
