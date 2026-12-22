---
type: CommandRun
title: Keychain credential storage survey for Freefall app
description: grep of README/SECURITY/docs plus `security dump-keychain` for service ai.freefall.app
resource: agentmemory://observation/obs_mxxhoe2z_27c0cd7a027a
tags: ["macOS Keychain", "credential storage", "API key injection via environment variables", "self-signed signing identity", "app permission persistence", "commandrun"]
timestamp: 2026-12-21T16:28:22.475375+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A grep across README.md, SECURITY.md, and docs plus a keychain dump confirmed where Freefall keeps API credentials: the login Keychain under service ai.freefall.app, with three accounts currently populated. This documents the app's credential-handling and signing/permissions design for future reference.

## Facts
- README.md line 68: onboarding asks for three permissions, lets the user pick a model and paste its key, saved in the login Keychain; a Demo model needs no key and no network.
- README.md line 536: app stores keys in the login Keychain and passes the model key, Live model key, and OpenAI voice key to the brain it starts as environment variables of that one process; never written to files or logs, and provider errors echoing keys are scrubbed.
- README.md line 270: brain default URL is ws://127.0.0.1:8765/v1/session; brain starts from the folder .venv or `uv run`; brain log is ~/Library/Logs/Freefall/brain.log; saving a key or changing model restarts the brain.
- README.md line 268: ad-hoc builds change signatures and break macOS permissions (Screen Recording, Accessibility, Input Monitoring, Microphone); `make app-stable` creates a self-signed identity in its own keychain via app/scripts/local-identity.sh on first run and reuses it.
- `security dump-keychain` for service "ai.freefall.app" returned three account entries: OPENAI_API_KEY, GEMINI_API_KEY, and KILO_API_KEY.

## Concepts
- macOS Keychain
- credential storage
- API key injection via environment variables
- self-signed signing identity
- app permission persistence

## Files
- `README.md`
- `SECURITY.md`
- `docs`
- `app/scripts/local-identity.sh`

_Importance: 5 · Confidence: 1_
