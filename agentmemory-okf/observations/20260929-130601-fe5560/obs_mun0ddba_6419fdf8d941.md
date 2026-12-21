---
type: CommandRun
title: Grep found @method registrations in methods_prompt.py
description: Searched for @method/@_rpc decorator registrations
resource: agentmemory://observation/obs_mun0ddba_6419fdf8d941
tags: ["RPC method registration", "decorator pattern", "Python subprocess grep", "commandrun"]
timestamp: 2026-09-29T18:27:06.019130+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Executed a Python snippet using subprocess to grep for @method and @_rpc decorator registrations in methods_prompt.py. The search successfully identified 15 method registrations, with prompt.submit at line 564 being the primary target. A minor SyntaxWarning was emitted about an invalid escape sequence in the pattern but did not affect results.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- @method("prompt.submit") registered at line 564
- 15 total @method decorators found across lines 564-1072
- Other methods include clipboard.paste (704), image.attach (728), pdf.attach (787), file.attach (845), prompt.background (909), clarify.lock (1015)
- SyntaxWarning issued: "\\|" is an invalid escape sequence in the grep pattern string

## Concepts
- RPC method registration
- decorator pattern
- Python subprocess grep

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
