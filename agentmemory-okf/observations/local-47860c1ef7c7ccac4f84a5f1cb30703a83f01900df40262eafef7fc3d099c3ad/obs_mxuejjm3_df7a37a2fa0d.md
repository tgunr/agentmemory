---
type: FileRead
title: Hermes for PopClip extension README
description: Post-tool-call output returning PopClip extension documentation
resource: agentmemory://observation/obs_mxuejjm3_df7a37a2fa0d
tags: ["PopClip extension", "macOS menu bar app integration", "API key in keychain", "HTTP API client", "Idempotency-Key", "fileread"]
timestamp: 2026-12-19T12:37:18.987358+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook returned documentation for the Hermes PopClip extension. The extension captures text from any macOS app, validates URL and API key, sends it to the Hermes API server over HTTP(S), and reports results via PopClip's UI. API keys live in the login keychain and user text is never modified on failure.

## Facts
- Hermes for PopClip sends selected macOS text or clipboard content to the Hermes API server via a PopClip extension
- Extension is a single PopClip JavaScript action (hermes.js) with no background service
- API key is stored in the macOS login keychain, never in the extension bundle
- Extension never edits text; on failure selection and clipboard are left unchanged
- Requires macOS 13.5 (Ventura) and PopClip 2026.7 build 5992
- Uses Authorization: Bearer header, fresh Idempotency-Key per invocation, and optional X-Hermes-Session-Key
- Contacts Hermes API server (default port 8642) via POST /v1/runs (send mode) and POST /v1/chat/completions (ask mode)
- Extension folder contains Config.plist and JavaScript; nothing to compile
- 401 responses open the extension settings; other failures show a short message and PopClip shaking X

## Concepts
- PopClip extension
- macOS menu bar app integration
- API key in keychain
- HTTP API client
- Idempotency-Key

## Files
- `Hermes.popclipext/Config.plist`
- `Hermes.popclipext/hermes.js`

_Importance: 5 · Confidence: 1_
