---
type: CommandRun
title: Inspected Hermes TUI stream callback and event payload classes
description: Code inspection of TUI gateway turn streaming and event contracts
resource: agentmemory://observation/obs_mun2u3jj_f37a690cc364
tags: ["Hermes TUI gateway", "streaming callbacks", "message.delta", "context reference preprocessing", "silence marker buffering", "TTS streaming", "history lock", "Python", "commandrun"]
timestamp: 2026-09-29T19:36:05.737679+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The inspection clarified how the Hermes TUI gateway turns streamed model output into message.delta events while handling context injection, TTS, reaction notes, and bot-mode silence suppression. It also identified the relevant event payload classes in events.py, which are useful for reasoning about streaming and completion contracts.

## Facts
- Executed sed and grep via execute_code to inspect /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py lines 640-702 and /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py.
- prompt_turn.py preprocesses prompts containing @ by importing agent.context_references.preprocess_context_references and agent.model_metadata.get_model_context_length, computing context length from agent model, base_url, api_key, provider, and config context length; if ctx.blocked it emits an error with ctx.warnings or Context injection refused and returns None, otherwise uses ctx.message.
- It stores st.prompt_text, routes turn images through _route_turn_images when images exist, checks event_presentation_muted for message.delta before starting TTS, and prepends SPEECH_INTERRUPTED_NOTE, pending reaction notes, and HUD surface note to run_message.
- _invoke_agent wires streaming callbacks; bot Chat mode buffers deltas until is_partial_silence_marker is false to avoid showing and then retracting a bare NO_REPLY silence marker.
- The stream callback appends inflight deltas to session history under session history_lock, builds a payload with text and optionally rendered from streamer.feed(delta), queues deltas to st.tts_queue when TTS is active, and emits message.delta.
- events.py defines MessageInterimPayload at line 126, MessageCompletePayload at line 183, and MessageReactionPayload at line 567.

## Concepts
- Hermes TUI gateway
- streaming callbacks
- message.delta
- context reference preprocessing
- silence marker buffering
- TTS streaming
- history lock
- Python

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 4 · Confidence: 1_
