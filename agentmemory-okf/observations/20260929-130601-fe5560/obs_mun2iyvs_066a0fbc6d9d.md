---
type: CommandRun
title: Inspected Hermes message.delta payload construction
description: Python gateway and desktop event-stream hooks examined for delta forwarding
resource: agentmemory://observation/obs_mun2iyvs_066a0fbc6d9d
tags: ["Python subprocess inspection", "sed and grep source scanning", "event streaming", "message.delta", "partial silence markers", "TTS queue", "history lock", "gateway response filters", "commandrun"]
timestamp: 2026-09-29T19:27:26.483970+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The inspection traced how streaming text deltas are buffered, filtered, persisted to inflight history, optionally rendered and TTS-queued, then emitted as message.delta from the Python gateway. It also checked where methods_prompt is bound and how the desktop hook might consume the event, finding no matching literal key in that desktop hook file.

## Facts
- In /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py around lines 690-701, message deltas are gated by agent._mute_notification_reply and optional partial-silence holding via is_partial_silence_marker.
- When a hold is active and delta is a string, delta is appended to hold["buf"]; if it is a partial silence marker, it is also appended to hold["held"] and no event is emitted; otherwise hold["held"] + delta becomes delta and held is reset.
- Under session["history_lock"], _append_inflight_delta(session, delta) is called, then payload is built with {"text": delta}.
- If streamer.feed(delta) returns non-None, payload gets a "rendered" key; if st.tts_queue is not None and delta is a string, delta is queued to TTS; finally _emit("message.delta", sid, payload) is called.
- server.py imports methods_prompt as _methods_prompt with methods_profiles and methods_session near line 3492 and references _methods_prompt near line 3506.
- methods_prompt.py uses _emit at lines 185, 502, 508, 515, 992, 1174, and 1176 for events including voice.transcript, session.info, error, and task events.
- A grep for the literal key 'message.delta' in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-message-stream/index.ts returned no output.

## Concepts
- Python subprocess inspection
- sed and grep source scanning
- event streaming
- message.delta
- partial silence markers
- TTS queue
- history lock
- gateway response filters

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-message-stream/index.ts`

_Importance: 5 · Confidence: 1_
