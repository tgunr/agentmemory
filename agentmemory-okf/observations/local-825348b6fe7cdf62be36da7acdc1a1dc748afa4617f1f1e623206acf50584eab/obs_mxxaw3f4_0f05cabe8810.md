---
type: FileRead
title: Read BrainLaunch.swift lines 380-470 showing brain command construction
description: Terminal sed command extracted Swift source from FreefallCore module
resource: agentmemory://observation/obs_mxxaw3f4_0f05cabe8810
tags: ["brain launch command construction", "Python interpreter resolution", "speech-to-text language codes", "freefall.cli serve", "fileread"]
timestamp: 2026-12-21T13:18:24.592525+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command read lines 380-470 of BrainLaunch.swift in the Freefall project. The excerpt reveals how the app constructs the command to launch its bundled Python brain server, including speech-to-text language arguments, local/stay-local logic, and interpreter resolution (bundled app Python > venv > uv run). This is core to understanding how FreefallCore manages the brain subprocess.

## Facts
- Command ran: cd /Users/davec/Work/freefall && sed -n '380,470p' app/Sources/FreefallCore/BrainLaunch.swift
- File path: app/Sources/FreefallCore/BrainLaunch.swift
- Code includes language code tuples for speech: de, pt, ar, hi, zh, ja, ko, ru
- serveArguments computed property passes --stt and --stt-language flags to brain based on LocalSpeechModel.named(model)
- staysLocal(brainReported:) returns true only when connected brain reported local speech-to-text
- command(install:bundlePath:uvCandidates:host:port:providerSpec:extraArguments:exists:) builds python -m freefall.cli serve command with --app-provider
- pythonCommand searches bundled Python first, then venv, then uv run

## Concepts
- brain launch command construction
- Python interpreter resolution
- speech-to-text language codes
- freefall.cli serve

## Files
- `app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 5 · Confidence: 1_
