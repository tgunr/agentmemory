---
type: conversation
title: How to use Gemini Live in Freefall
description: User asked for explanation; assistant provided setup and usage steps
resource: agentmemory://observation/obs_mxw4njrk_23338fce4c47
tags: ["Gemini Live", "Freefall AI app", "API key configuration", "Screen Recording permissions", "Accessibility permissions", "live AI assistant", "conversation"]
timestamp: 2026-12-20T17:36:02Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 4
confidence: 1
---
# Summary

The user asked how to use Gemini Live, and the assistant explained the full setup path in Freefall: obtain a Gemini API key from AI Studio, save it in Freefall's Model settings under GEMINI_API_KEY (which restarts the brain and loads the key from the Keychain as an env var), ensure Voice is not set to local-only, grant Screen Recording and Accessibility permissions, then enable Live in the popover. Live keeps the mic open, streams screen at ~1 fps, uses gemini-live-1 at 16 kHz, speaks back within the same session, and can be stopped with Esc twice.

## Facts
- Gemini Live is the default Live model in Freefall; only an API key needs to be configured.
- Get a Gemini API key at https://aistudio.google.com/apikey; AI Studio keys have a free tier with rate limits.
- Save the key via Freefall menu-bar icon → Settings → Models → API keys: pick GEMINI_API_KEY, paste, Save; saving restarts the brain.
- The app reads the key from the login Keychain at brain launch and passes it as the GEMINI_API_KEY environment variable.
- Voice setting "Voice stays on this Mac" must be off and no local speech model selected for Live to work.
- Required permissions: Microphone (already allowed), Screen Recording (to watch screen), Accessibility (to click/type).
- Turn Live on via popover flip; accept Google (Gemini Live) disclosure once if not already accepted.
- Live behavior: mic stays open continuously, screen frames ~1 fps while talking (gemini-live-1, 16 kHz audio), speaks back in same session, safety gate and current mode apply, popover subtitle shows "gemini-live-1 · 1 fps".
- Stop Live by pressing Esc twice or flipping Live off in the popover.

## Concepts
- Gemini Live
- Freefall AI app
- API key configuration
- Screen Recording permissions
- Accessibility permissions
- live AI assistant

_Importance: 4 · Confidence: 1_
