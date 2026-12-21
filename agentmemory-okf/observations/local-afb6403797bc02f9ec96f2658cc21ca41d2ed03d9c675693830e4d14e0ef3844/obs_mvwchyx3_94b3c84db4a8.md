---
type: FileRead
title: Read TUI gateway callback registry and workspace helper
description: agent_callbacks.py lines 150 onward defines event callbacks and _apply_project_workspace
resource: agentmemory://observation/obs_mvwchyx3_94b3c84db4a8
tags: ["Python callbacks", "TUI gateway", "event callback registry", "session workspace", "cwd re-anchoring", "project tools", "fileread"]
timestamp: 2026-10-31T11:56:13.955114+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 2
confidence: 1
---
# Summary

The read shows how the TUI gateway forwards tool, UI, reaction, notice, clarify, and desktop GUI events through a callback object, plus a helper for project-driven workspace changes. This is relevant for tracing event plumbing and safe session cwd updates.

## Facts
- Read /Users/davec/.hermes/hermes-agent/tui_gateway/agent_callbacks.py with offset 150 and limit 70; output was truncated after the _sessions reference.
- The callback registry includes tool_start_callback, tool_complete_callback, tool_result_metadata_callback, tool_progress_callback, tool_gen_callback, thinking_callback, reaction_callback, reasoning_callback, status_callback, notice_callback, notice_clear_callback, clarify_callback, read_terminal_callback, read_preview_callback, drive_preview_callback, read_window_below_callback, connection_callback, tour_callback, theme_callback, and setup_beat_callback.
- read_terminal_callback uses _read_block for terminal.read with budget 30 and read_preview_callback uses _read_block for preview.read with budget 45; drive_preview_callback calls _preview_action_request; read_window_below_callback calls _ask with window.read and timeout 30; connection_callback emits connection.request and returns None for fire-and-forget; tour_callback calls _tour_request; theme_callback calls theme_request; setup_beat_callback calls _setup_beat_request.
- A comment says the preview probe ladder lives in server.py _preview_action_request so an absent renderer fails fast instead of burning 45s per action, referencing issue #94272.
- Interim assistant commentary is gated on display.interim_assistant_messages; _run_prompt_submit overwrites it per turn and clears it so a stale closure cannot fire.
- _apply_project_workspace is an intentional workspace move from project_* tools that re-anchors the live session cwd and pushes session.info; it is the only auto-cwd path and is triggered by an explicit tool call, never a cd; task_id is the durable session_key.

## Concepts
- Python callbacks
- TUI gateway
- event callback registry
- session workspace
- cwd re-anchoring
- project tools

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`

_Importance: 2 · Confidence: 1_
