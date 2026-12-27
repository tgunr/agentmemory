---
type: FileRead
title: Read slash.exec helpers and command dispatch code
description: Inspected methods_slash.py and methods_tools.py in tui_gateway
resource: agentmemory://observation/obs_mtok89o7_e0a3b4157d45
tags: ["slash command handlers", "live session command output", "handler registry", "method_ctx.bind_module", "fileread"]
timestamp: 2026-09-05T15:51:04.169245+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

Read the top of methods_slash.py to understand slash.exec live-session command handling, including review and usage formatting helpers. Also requested sections of methods_tools.py covering command.dispatch and _dispatch_quick, but the output was truncated before those sections appeared. This matters for understanding how slash commands route to live sessions and how tool commands dispatch.

## Facts
- methods_slash.py defines slash.exec helpers for live-session command output and side-effect mirroring after worker slash commands
- Handler bodies are rebound onto server.py globals at install time via method_ctx.bind_module, referencing server.py globals bare
- _ISOLATED_SESSION_READ_COMMANDS = frozenset({"context", "tools", "help"})
- _NO_AGENT_USAGE = "(_._) No active agent -- send a message first." and _NO_AGENT = "No active agent -- send a message first."
- _format_live_review_output dispatches /review against the live session's agent via async delegation rail, stamped with parent's durable session_id
- _format_live_usage_output builds a Session Token Usage report from session usage snapshot and history
- Output was truncated; methods_tools.py command.dispatch (around line 158) and _dispatch_quick (lines 360-460) content not fully visible

## Concepts
- slash command handlers
- live session command output
- handler registry
- method_ctx.bind_module

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_slash.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
