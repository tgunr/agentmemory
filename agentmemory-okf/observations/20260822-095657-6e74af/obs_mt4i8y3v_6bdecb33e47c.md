---
type: FileRead
title: Read MoA one-shot model switch and /focus logic in methods_tools.py
description: Lines 640-699 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py (2599 total lines, 101755 bytes)
resource: agentmemory://observation/obs_mt4i8y3v_6bdecb33e47c
tags: ["MoA (Mixture of Agents)", "model override", "TUI gateway", "config persistence", "focus view display-only", "hermes_cli.focus_view", "fileread"]
timestamp: 2026-08-22T15:00:13.095622+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

The read surfaced the TUI gateway implementation for a one-shot MoA model override that avoids persisting a virtual provider to config.yaml, plus the display-only /focus command sharing the Ink TUI's config.set state machine. This is useful for understanding how model switching and focus-view state are coordinated across TUI surfaces.

## Facts
- Code implements a one-shot MoA (Mixture of Agents) model switch using _apply_model_switch with confirm_expensive_model=False, pin_session_override=True, and persist_override=False so the virtual MoA provider is never written to config.yaml.
- When a live agent exists, its client is swapped in place so the current turn runs MoA; on exception it pops session["moa_one_shot_restore"] and returns _err(rid, 5030, "moa unavailable: ...").
- When no agent exists yet (lazy/fresh session), it sets session["model_override"] with provider "moa", model preset, base_url "moa://local", api_key "moa-virtual-provider", and api_mode "chat_completions"; the override is consumed by the first build.
- The command returns _ok with type "send" and a notice that the previous model will be restored after this turn.
- /focus is display-only and routed through the same config.set branch as the Ink TUI slash command for one shared state machine and persistence path.
- /focus uses hermes_cli.focus_view helpers format_focus_status, format_focus_toggle_message, and resolve_focus_arg; status reads display.focus_view and falls back to display.focus_saved_tool_progress or _load_tool_progress_mode.

## Concepts
- MoA (Mixture of Agents)
- model override
- TUI gateway
- config persistence
- focus view display-only
- hermes_cli.focus_view

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
