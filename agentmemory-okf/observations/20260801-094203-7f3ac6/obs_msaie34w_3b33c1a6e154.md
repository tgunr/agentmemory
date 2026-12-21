---
type: Search
title: Bang shell handling in Hermes CLI
description: Content search of cli.py for bang shell dispatch and implementation references
resource: agentmemory://observation/obs_msaie34w_3b33c1a6e154
tags: ["bang shell mode", "CLI input loop", "slash-command routing", "conversation history", "prompt caching", "gateway cron API execution safety", "search"]
timestamp: 2026-08-01T15:11:07.576047+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 2
confidence: 1
---
# Summary

A content search of the Hermes CLI found references to bang-shell handling across the input loop and implementation. The dispatch order shows exclamation-prefixed commands run before slash routing and conversation logging, avoiding tokens and model turns while disabling this mode in non-interactive contexts. This is useful for understanding CLI command dispatch and shell execution safety.

## Facts
- search_files queried /Users/davec/.hermes/hermes-agent/cli.py with pattern handle_bang_shell|bang_shell, context 3, and content output mode; total_count was 47.
- handle_bang_shell is defined near line 9639 and returns a bool; it handles submissions starting with an exclamation and returns False when the text is not a bang command or bang mode is disabled for the context.
- The docstring says bang shell execution is dispatched before slash-command routing and before self.conversation_history, making it free of model tokens and leaving role alternation and prompt caching untouched; the invariant is covered by tests/cli/test_bang_shell_mode.py.
- One input loop around line 7036 calls self.handle_bang_shell(text), then resets the input buffer and invalidates the app if it returns true.
- Another input path around line 17272 checks that a file drop is absent, user_input is a string, and handle_bang_shell returns true, then continues; it is checked before slash routing and the chat path so no model turn or history entry occurs.
- bang_shell_enabled() gates execution; gateway, cron, and API contexts have no composer or human keyboard and already have their own shells, so text routes normally instead of becoming remote execution.

## Concepts
- bang shell mode
- CLI input loop
- slash-command routing
- conversation history
- prompt caching
- gateway cron API execution safety

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 2 · Confidence: 1_
