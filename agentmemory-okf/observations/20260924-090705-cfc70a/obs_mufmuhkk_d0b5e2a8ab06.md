---
type: FileRead
title: Read tui_gateway/methods_prompt.py lines 134-198
description: ~/.hermes/hermes-agent/tui_gateway/methods_prompt.py, truncated at offset 198 of 1266 lines
resource: agentmemory://observation/obs_mufmuhkk_d0b5e2a8ab06
tags: ["message reactions", "voice chat stop phrase", "hosted room turn proof", "TUI prompt submission", "sesión de base de datos", "fileread"]
timestamp: 2026-09-24T14:34:06.833411+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

Read a section of methods_prompt.py containing reaction note generation, typed voice stop phrase handling, and hosted submit error validation. This shows how user message reactions are surfaced to the model as seen-once notes, how typed stop phrases terminate backend voice chats at a single server-side choke point, and how hosted room turns are validated. Useful context for TUI prompt submission flow and voice/reaction features.

## Facts
- File has 1266 total lines, 65777 bytes; read showed lines 134-198 (65 lines)
- _pending_reaction_notes builds model-input note blocks for unseen user reactions since last turn, gated on display.message_reactions config
- Reaction rows are stamped seen on read via db.take_unseen_reactions(session_key, author="user")
- Reaction text snippets are truncated to 120 chars with ellipsis; attachment/tool-only rows get a generic note
- _typed_stop_phrase_response ends voice chat when a bare stop phrase is typed while backend voice mode is on (typed twin of spoken stop phrase, PR #73106)
- Typed stop phrase handling calls _end_voice_chat(stop_loop=True, stop_tts=True) and emits voice.transcript with stop_phrase:true
- _HOSTED_TASK_FIELDS constant = {room_id, task_id, thread_id, turn_id, execution_generation, member_id}
- _hosted_submit_error validates hosted-room turn proof and requires session source == "bot_room" else returns error 4120

## Concepts
- message reactions
- voice chat stop phrase
- hosted room turn proof
- TUI prompt submission
- sesión de base de datos

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_
