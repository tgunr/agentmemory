---
type: CommandRun
title: grep finds gpt-6-luna as default decider across codebase
description: Terminal search for decider and gpt-6-luna references in freefall project
resource: agentmemory://observation/obs_mxw2qudy_51b017478e90
tags: ["decider", "OpenAI Decisions API", "gpt-6-luna", "commandrun"]
timestamp: 2026-12-20T16:42:36.502889+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal grep across the freefall codebase confirmed "openai:gpt-6-luna" is the default decider, referenced in both Python backend (config.py, decide package, openai_responses.py) and Swift client (AppState, Protocol, Disclosure, Connect). The OpenAI Decisions API implementation strictly requires the gpt-6-luna model name.

## Facts
- Default decider is "openai:gpt-6-luna" in src/freefall/config.py line 192
- OpenAI Decisions API implementation in src/freefall/decide/openai_decisions.py requires model "gpt-6-luna" and raises ValueError otherwise
- config.py defines allowed_deciders list field (line 236) and decider env var handling (lines 91-92)
- Swift client references decider in AppState.swift, Connect.swift, Protocol.swift, and Disclosure.swift
- Python decide package (__init__.py, openai_decisions.py) and providers/openai_responses.py all use gpt-6-luna

## Concepts
- decider
- OpenAI Decisions API
- gpt-6-luna

## Files
- `src/freefall/config.py`
- `src/freefall/decide/__init__.py`
- `src/freefall/decide/openai_decisions.py`
- `src/freefall/providers/openai_responses.py`
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallCore/Protocol.swift`
- `app/Sources/FreefallCore/Disclosure.swift`
- `app/Sources/freefall-client/Connect.swift`

_Importance: 5 · Confidence: 1_
