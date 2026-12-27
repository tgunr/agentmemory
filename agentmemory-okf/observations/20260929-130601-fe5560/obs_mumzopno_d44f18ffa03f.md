---
type: FileRead
title: Read TUI runtime mixin chat turn handling
description: Lines 80-129 of cli_tui_runtime_mixin.py
resource: agentmemory://observation/obs_mumzopno_d44f18ffa03f
tags: ["TUI runtime mixin", "chat turn processing", "file drop detection", "slash command dispatch", "voice chat stop phrases", "fileread"]
timestamp: 2026-09-29T18:07:55.612772+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read lines 80-129 of the TUI runtime mixin, which preprocesses user input before dispatching to the chat agent. The code handles typed voice stop phrases, file drop detection (images and other files), resume session selection, bang shell commands, slash commands, and paste reference expansion, then executes self.chat() with post-turn cleanup in a finally block.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py
- Lines read: 80-129 of 501 total lines (offset=80, limit=50)
- Typed bare stop phrases end active voice chat via self._typed_voice_stop(user_input)
- File drops detected before dispatch; images appended to submit_images, other files embedded as text in user_input
- Bare number after /resume selects session via self._consume_pending_resume_selection
- Slash commands dispatched via self._tui_run_slash_input, may return agent seed string
- Paste references expanded via self._expand_paste_references when _PASTE_REF_RE matches
- Chat executed with self.chat(notification_preview or user_input, images=submit_images or None, voice_input=is_voice_input)
- self._tui_after_turn() called in finally block for post-turn cleanup

## Concepts
- TUI runtime mixin
- chat turn processing
- file drop detection
- slash command dispatch
- voice chat stop phrases

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py`

_Importance: 4 · Confidence: 1_
