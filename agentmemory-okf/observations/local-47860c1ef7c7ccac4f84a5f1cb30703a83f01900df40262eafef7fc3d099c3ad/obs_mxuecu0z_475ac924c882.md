---
type: FileRead
title: Read Hermes PopClip client helper library
description: hermes-client.js contains plain-JS helpers for the Hermes PopClip extension, tested independently of PopClip globals
resource: agentmemory://observation/obs_mxuecu0z_475ac924c882
tags: ["PopClip extension JavaScript helper", "injectable transport pattern", "App Transport Security endpoint validation", "PopClip", "fileread"]
timestamp: 2026-12-19T12:32:05.891809+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 3
confidence: 1
---
# Summary

Read the hermes-client.js module, a dependency-free JavaScript helper for the Hermes PopClip extension. It provides URL validation, input resolution, and option normalization with retry/backoff constants, designed to run in both Node tests and PopClip via an injectable transport.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js
- Task ID: t_910c8483; integration contract: popclip-hermes/INTEGRATION.md
- File must not reference popclip or pasteboard globals; HTTP via injectable transport
- Constants: DEFAULT_ENDPOINT=http://127.0.0.1:8642, SEND_TIMEOUT=15s, ASK_TIMEOUT=120s, MAX_RETRIES=1, MAX_RETRY_WAIT_MS=5000, LARGE_TEXT_WARNING_CHARS=200000
- Functions include toText, isEnabled, normalizeEndpoint, isLoopbackOrIp, validateEndpoint, resolveInput
- validateEndpoint enforces http only to loopback/IP; https required for named hosts per macOS ATS
- resolveInput prefers selection, falls back to clipboard when enabled, throws if nothing usable

## Concepts
- PopClip extension JavaScript helper
- injectable transport pattern
- App Transport Security endpoint validation
- PopClip

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js`

_Importance: 3 · Confidence: 1_
