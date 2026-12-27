---
type: CommandRun
title: Inspect test.sh and privacy docs provider table
description: Read Swift test runner and provider data-leakage documentation
resource: agentmemory://observation/obs_mxw0woeq_a4c0742db44f
tags: ["Swift test runner", "Command Line Tools rpath workaround", "Keychain isolation for tests", "provider data privacy", "commandrun"]
timestamp: 2026-12-20T15:51:09.458333+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

The command displayed the Swift test runner script and a section of the privacy documentation. test.sh handles CLT-only environments by injecting rpath flags for Testing.framework and isolates tests from real Keychain via a dedicated service name. The docs table enumerates per-provider data exposure and confirms local-only handling for Ollama/LM Studio/vLLM plus no telemetry and Keychain-only API key storage.

## Facts
- app/scripts/test.sh runs the Swift test suite; sets FREEFALL_KEYCHAIN_SERVICE to ai.freefall.tests by default to avoid touching real Keychain items
- When Command Line Tools present without full Xcode (no sdk platform path), test.sh adds -F/-rpath flags for Testing.framework and lib_TestingInterop.dylib
- Extra args are forwarded to swift test (e.g. --filter ParserTests)
- docs/what-leaves-your-computer/index.html table lists providers and data sent: OpenAI (frames, audio, accessibility), Anthropic (frames, accessibility), Gemini (frames, audio, accessibility), OpenRouter (frames, accessibility), TypeSafe/Jev (current frame only), Local providers stay on machine
- Docs state no telemetry; API keys stored in login Keychain, handed only to local brain process, never written to files/logs, scrubbed from provider errors

## Concepts
- Swift test runner
- Command Line Tools rpath workaround
- Keychain isolation for tests
- provider data privacy

## Files
- `app/scripts/test.sh`
- `docs/what-leaves-your-computer/index.html`

_Importance: 4 · Confidence: 1_
