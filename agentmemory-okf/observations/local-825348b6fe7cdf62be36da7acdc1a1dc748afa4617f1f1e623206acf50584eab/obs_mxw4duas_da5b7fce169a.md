---
type: Search
title: README grep for "live" in Freefall repo
description: Documentation search over README.md for Live mode and live voice features
resource: agentmemory://observation/obs_mxw4duas_da5b7fce169a
tags: ["Live mode", "full-duplex voice", "realtime multimodal model", "dry-run flag", "search"]
timestamp: 2026-12-20T17:28:29.092827+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

Searched README.md for "live" to gather documentation on Freefall's Live voice and Live mode features. Results cover the distinction between the --live dry-run flag and Live mode, supported providers, privacy behavior, and benchmarking command.

## Facts
- Freefall supports full-duplex Live voice (opt-in) using Google's gemini-live-duplex-1 model
- Live mode is a preview: always-on voice and screen session with one realtime multimodal model
- Live streams voice and whole screen to the Live model; Private mode captures only the picked app
- Providers: gemini-live:<model> (default), openai-realtime:<model>, qwen:<model> (experimental), fake:fixture (offline)
- --live flag turns off dry-run and is separate from Live mode
- --stt whisper-local refuses Live mode because Live streams mic to model
- Live can be enabled via app popover or headless: app/build/freefall-client connect --target-app FixtureApp --mode background --live
- freefall bench live compares Live mode vs planner loop on FixtureApp, reports runs, success rate, median/p95 latencies

## Concepts
- Live mode
- full-duplex voice
- realtime multimodal model
- dry-run flag

## Files
- `/Users/davec/Work/freefall/README.md`

_Importance: 3 · Confidence: 1_
