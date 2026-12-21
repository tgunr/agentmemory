---
type: FileRead
title: Read Hermes.popclipext README.md documentation
description: Post-tool-call output for reading the PopClip extension README at workspace t_910c8483
resource: agentmemory://observation/obs_mxuecpy8_951a9366c58e
tags: ["PopClip extension", "Hermes API integration", "macOS App Transport Security", "Idempotency-Key", "popclip.settingsRequiredError", "fileread"]
timestamp: 2026-12-19T12:32:00.608578+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 2
confidence: 1
---
# Summary

Read the README.md for the Hermes.popclipext PopClip extension, which documents how the extension captures text from selection or clipboard and sends it to a Hermes API server. The file describes installation on macOS, all configurable settings, the script behavior including endpoint construction and idempotency keys, and minimum version requirements for PopClip and macOS.

## Facts
- Tool: read_file, path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/README.md, status: ok, duration_ms: 74
- Hermes.popclipext is a PopClip extension that sends the current selection or clipboard text to Hermes as chat content
- The full PopClip to Hermes contract (endpoints, payloads, auth, error handling, clipboard rules) lives in INTEGRATION.md from task t_1d79f8ff
- Extension files: Config.plist, hermes.js, lib/hermes-client.js, README.md
- Minimum versions: PopClip 2026.7 (5992), macOS 13.5; uses secret option type and popclip.settingsRequiredError()
- Settings include Hermes URL (default http://127.0.0.1:8642), API key (keychain secret), Conversation key (X-Hermes-Session-Key), Action (send/ask), Ask reply, clipboard fallback, trim whitespace, Model/Provider, Timeout
- Script captures text, validates endpoint/API key via popclip.settingsRequiredError(), then POSTs to {endpoint}/v1/runs or /v1/chat/completions for ask mode with Idempotency-Key and optional conversation header
- Plain http is only accepted for localhost or numeric IP due to macOS App Transport Security; named hosts require https

## Concepts
- PopClip extension
- Hermes API integration
- macOS App Transport Security
- Idempotency-Key
- popclip.settingsRequiredError

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/README.md`

_Importance: 2 · Confidence: 1_
