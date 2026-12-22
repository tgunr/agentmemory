---
type: conversation
title: Freefall app rebuilt, installed, and relaunched with reconnect fix
description: Post-build verification after `make app`; mode-change session reconnect now works
resource: agentmemory://observation/obs_mxxbujpc_868d228b9174
tags: ["app build and deploy verification", "mode-change reconnect fix", "Gemini Live API error code 1011", "voice settings reset", "Freefall app brain subprocess", "conversation"]
timestamp: 2026-12-21T13:45:12Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 5
confidence: 1
---
# Summary

The user ran `make app` to build Freefall, then installed and relaunched it. All verification checks passed: binary hashes match across build, /Applications, and the running instance; the app and its brain subprocess are communicating over localhost:8765 with an established TCP connection; and a fresh session run log was created. The build includes a fix so that switching modes in the popover reopens the WebSocket session immediately rather than showing "Not connected." The conversation also notes that Gemini Live is unusable due to depleted AI Studio prepayment credits (Google error code 1011), and that Voice settings were reset to voiceLocal=0 with an empty speech model as a side effect of the failed Live attempts.

## Facts
- `make app` exited 0 in 34s producing binary 52d9bdc5… including mode-change reconnect fix from commit 9d90ebe
- /Applications/Freefall.app replaced via ditto; hashes of app/build, /Applications, and running binary match 52d9bdc5…
- App signed as ai.freefall.app with local identity
- App running pid 43394; brain pid 43627 on 127.0.0.1:8765 with args --app-provider kilo:kilo-auto/efficient --stt-language en
- brain.log: listening on ws://127.0.0.1:8765/v1/session (provider=kilo:kilo-auto/efficient decider=openai:gpt-6-luna)
- TCP 127.0.0.1:52094 ↔ 8765 ESTABLISHED; control socket returns {"value": []} — connected, no tasks
- Fresh run log s_5cbdc97aa891444a93c970383afe4b42.jsonl opened in ~/Library/Application Support/Freefall/runs/
- Mode switching in popover now reopens session immediately instead of parking on "Not connected"
- Gemini Live failed with Google code=1011 "Your prepayment credits are depleted" — affects gemini-live-1 and gemini-4-live fallback
- Voice settings now voiceLocal=0 with empty speech model, presumably from the Live attempt

## Concepts
- app build and deploy verification
- mode-change reconnect fix
- Gemini Live API error code 1011
- voice settings reset
- Freefall app brain subprocess

## Files
- `/Applications/Freefall.app`
- `~/Library/Application Support/Freefall/runs/s_5cbdc97aa891444a93c970383afe4b42.jsonl`

_Importance: 5 · Confidence: 1_
