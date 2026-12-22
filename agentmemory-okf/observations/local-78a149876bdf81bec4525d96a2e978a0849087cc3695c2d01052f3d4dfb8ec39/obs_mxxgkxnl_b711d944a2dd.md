---
type: CommandRun
title: Search "speak" mentions in freefall README and docs
description: grep for "speak" across README.md and docs markdown in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxgkxnl_b711d944a2dd
tags: ["speech-to-text", "spoken replies", "live mode realtime multimodal", "gemini-live-1", "--stt-language option", "⌃Space talk shortcut", "commandrun"]
timestamp: 2026-12-21T15:57:41.601916+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A grep of "speak" in the freefall project docs surfaced the speech/voice feature set: talk shortcut, spoken replies, voice input, language selection, and live mode. These details clarify how speech features are documented and which voice model is the default.

## Facts
- README.md:87 — Hold the talk shortcut (⌃Space by default) and speak, or click the menu bar icon and type.
- README.md:151 — Spoken replies are off by default; enabling Speak replies (Settings > Voice) speaks every reply as it arrives, on Mac with no key and no network; optional OpenAI voice; ⌃Space or Esc stops speech.
- README.md:158 — Voice input via live microphone or WAV file; partial transcripts are checked while speaking and the agent starts as soon as the request is complete.
- README.md:160 — `--stt-language es` (also fr, de, pt-BR, ar, hi, zh, ja, ko, ru ...) routes to speech-to-text and tells the planner how to read you; commands stay English.
- README.md:239 — Live mode keeps one realtime multimodal model connected: hears continuously, sees screen changes (~1 frame/sec while talking, fewer when idle), acts via tool calls while still speaking; separate from `--live` flag which only disables dry-run.
- docs/release-notes/v0.3.0.md:36 — Live voice defaults to Google's gemini-live-1, chosen by measurement (started speaking sooner than the previous default, obeyed "stop" every time); on connection failure it falls back to Google's previous Live model, never another company; a previously chosen model is kept.

## Concepts
- speech-to-text
- spoken replies
- live mode realtime multimodal
- gemini-live-1
- --stt-language option
- ⌃Space talk shortcut

## Files
- `README.md`
- `docs/release-notes/v0.3.0.md`

_Importance: 3 · Confidence: 1_
