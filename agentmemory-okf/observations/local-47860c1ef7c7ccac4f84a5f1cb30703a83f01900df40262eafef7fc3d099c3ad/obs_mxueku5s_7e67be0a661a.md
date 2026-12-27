---
type: FileRead
title: Read Hermes for PopClip README
description: popclip-hermes/README.md documentation
resource: agentmemory://observation/obs_mxueku5s_7e67be0a661a
tags: ["PopClip extension", "macOS keychain", "Hermes API server", "JavaScript action", "REST API", "fileread"]
timestamp: 2026-12-19T12:38:19.312999+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 2
confidence: 1
---
# Summary

Read the README.md for the Hermes for PopClip extension. The document describes how the PopClip extension captures selected text, sends it to the Hermes API server via HTTP, and displays or pastes the response. Key architectural details include keychain-based API key storage, read-only operation, and the extension/API server division of responsibilities.

## Facts
- Hermes for PopClip is a PopClip extension that sends selected text (or clipboard text when nothing is selected) to a Hermes conversation
- Extension files: Hermes.popclipext folder containing Config.plist and JavaScript (hermes.js), nothing to compile
- Requires macOS 13.5 (Ventura) and PopClip 2026.7 (build 5992)
- API key is stored in the macOS login keychain, never in the extension bundle
- Extension never edits text; on failure selection and clipboard are left unchanged
- Hermes API server defaults to port 8642 with POST /v1/runs (send) and POST /v1/chat/completions (ask) endpoints
- Requests use Authorization: Bearer header and Idempotency-Key header
- File path: /home/davec/.hermes/kanban/workspaces/t_73196033/popclip-hermes/README.md

## Concepts
- PopClip extension
- macOS keychain
- Hermes API server
- JavaScript action
- REST API

## Files
- `/home/davec/.hermes/kanban/workspaces/t_73196033/popclip-hermes/README.md`

_Importance: 2 · Confidence: 1_
