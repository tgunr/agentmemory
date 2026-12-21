---
type: CommandRun
title: Verified Freefall macOS app and local CLI server processes
description: Post-tool diagnostic check of running Freefall processes on the host
resource: agentmemory://observation/obs_mxw06f7e_376c85ae3eee
tags: ["Freefall app", "freefall.cli serve", "local server port 8765", "Ollama model provider", "process verification", "commandrun"]
timestamp: 2026-12-20T15:30:44.474556+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

The agent checked whether both the Freefall desktop app and its local CLI server were running, confirming the server is bound to 127.0.0.1:8765 using the ollama qwen3-vl:4b-instruct model provider. This establishes the dev environment state for debugging the Freefall app.

## Facts
- macOS app running: PID 47020, elapsed 01:58, executable /Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall
- CLI server running: PID 47023, /Users/davec/Work/freefall/.venv/bin/python -m freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider ollama:qwen3-vl:4b-instruct
- Command exited 0 with no error output; check completed in ~542ms

## Concepts
- Freefall app
- freefall.cli serve
- local server port 8765
- Ollama model provider
- process verification

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`
- `/Users/davec/Work/freefall/.venv`

_Importance: 2 · Confidence: 1_
