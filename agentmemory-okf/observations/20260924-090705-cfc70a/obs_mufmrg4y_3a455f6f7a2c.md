---
type: CommandRun
title: Inspect TUI gateway prompt.submit and slash dispatch
description: Hermes agent TUI gateway and desktop prompt submit search
resource: agentmemory://observation/obs_mufmrg4y_3a455f6f7a2c
tags: ["prompt.submit", "TUI gateway", "slash command dispatch", "session history truncation", "ordinal-based truncation", "compute host bridge", "desktop submit path", "commandrun"]
timestamp: 2026-09-24T14:31:45.006742+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

A terminal command inspected Hermes agent TUI gateway prompt and slash handling plus the desktop submit path. It found prompt.submit implementation and routing safeguards in tui_gateway, but the desktop portion of the output was truncated.

## Facts
- Command searched ~/.hermes/hermes-agent/tui_gateway for prompt, slash, and bang dispatch and searched apps/desktop/src for prompt.submit and session.create; output was truncated before desktop results appeared.
- tui_gateway includes methods_prompt.py, methods_slash.py, methods_session.py, methods_session_control.py, methods_session_foreign.py, methods_session_model_guard.py, methods_bot_relay.py, and methods_complete.py.
- methods_prompt.py contains prompt.submit implementation starting near line 167, including truncation logic with refusals for unconfirmed truncation, ordinal mismatch, empty truncation, and replace_messages failure.
- host_supervisor.py maps prompt.submit and session.interrupt to turn-path and prompt.submit.truncate to idle-gated.
- compute_host_bridge.py defines _submit_prompt_to_compute_host and notes prompt.submit can fail open to the in-process path; hosted_room_server_rpc.py calls prompt.submit; methods_bot_relay.py lands DMs through prompt.submit when a live Bot Chat has no mailbox.

## Concepts
- prompt.submit
- TUI gateway
- slash command dispatch
- session history truncation
- ordinal-based truncation
- compute host bridge
- desktop submit path

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_slash.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_session.py`
- `~/.hermes/hermes-agent/tui_gateway/host_supervisor.py`
- `~/.hermes/hermes-agent/tui_gateway/compute_host_bridge.py`
- `~/.hermes/hermes-agent/tui_gateway/hosted_room_server_rpc.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_bot_relay.py`

_Importance: 3 · Confidence: 1_
