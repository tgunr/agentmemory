---
type: CommandRun
title: grep found prompt.submit handler implementation
description: Searched TUI gateway methods for prompt submission logic
resource: agentmemory://observation/obs_mufcr3mq_4e3664d58ee5
tags: ["prompt.submit", "method handler registration", "TUI gateway", "commandrun"]
timestamp: 2026-09-24T09:51:32.635993+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the TUI gateway methods directory for prompt submission patterns and located the prompt.submit method handler implementation in methods_prompt.py, along with references across several other module files. This establishes where prompt input is processed, truncated, and persisted in the Hermes agent TUI gateway.

## Facts
- Command: grep -rn "prompt.submit\|handle.*prompt\|submit.*input" --include=*.py tui_gateway/methods*.py | head -30
- prompt.submit is registered as a method handler at tui_gateway/methods_prompt.py:564 via @method("prompt.submit")
- _run_prompt_submit is called at tui_gateway/methods_prompt.py:520
- prompt.submit logic spans tui_gateway/methods_prompt.py lines 167-520 including truncation, history persistence, and refusal paths
- Other files referencing prompt.submit: methods_bot_relay.py (lines 166, 173), methods_images.py (line 84), methods_session.py (lines 373, 750), methods_tools.py (line 1037)

## Concepts
- prompt.submit
- method handler registration
- TUI gateway

## Files
- `tui_gateway/methods_prompt.py`
- `tui_gateway/methods_bot_relay.py`
- `tui_gateway/methods_images.py`
- `tui_gateway/methods_session.py`
- `tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
