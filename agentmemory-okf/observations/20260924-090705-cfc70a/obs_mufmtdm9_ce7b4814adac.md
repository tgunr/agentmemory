---
type: CommandRun
title: Explored methods_prompt.py handler structure and line counts
description: grep for def/@method in tui_gateway/methods_prompt.py and wc -l on gateway files
resource: agentmemory://observation/obs_mufmtdm9_ce7b4814adac
tags: ["method decorator pattern", "TUI gateway", "message history truncation", "session persistence", "underscore-prefixed private helpers", "commandrun"]
timestamp: 2026-09-24T14:33:15.054435+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

The terminal command inspected the structure of tui_gateway/methods_prompt.py, revealing a mix of private underscore-prefixed helper functions and public @method-decorated API handlers for prompt submission, clipboard, image, PDF, and file attachments. Line counts show gateway/run_inbound.py is the largest file at 2182 lines, while methods_prompt.py is 1266 lines. This establishes the module layout for the TUI gateway prompt handling layer.

## Facts
- tui_gateway/methods_prompt.py is 1266 lines; gateway/run_inbound.py is 2182 lines; gateway/bang_shell.py is 136 lines; hermes_cli/bang_shell.py is 141 lines; total 3725 lines
- Public handlers use @method decorators: prompt.submit (line 564), clipboard.paste (712), image.attach (736), image.attach_bytes (764), pdf.attach (842), file.attach (900), image.detach (923), input.detect_drop (938)
- Private underscore-prefixed helpers handle history truncation (lines 68-270), session persistence (_persist_session_row_for_submit at 447), turn locking (_lock_in_submit_turn at 529), and error formatting

## Concepts
- method decorator pattern
- TUI gateway
- message history truncation
- session persistence
- underscore-prefixed private helpers

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `~/.hermes/hermes-agent/gateway/run_inbound.py`
- `~/.hermes/hermes-agent/gateway/bang_shell.py`
- `~/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
