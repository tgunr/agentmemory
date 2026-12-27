---
type: FileRead
title: Read Hermes PopClip extension README
description: /home/davec/.hermes/kanban/attachments/t_025d5325/README.md
resource: agentmemory://observation/obs_mxyjyhd1_9d9113ac3c00
tags: ["PopClip extension", "Hermes API server", "macOS Accessibility permission", "fileread"]
timestamp: 2026-12-22T10:19:58.693206+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

Read the README for a Hermes PopClip extension that bridges selected text from any macOS app to the Hermes API server. It covers requirements, request flow, and configuration; output was truncated at 80 lines.

## Facts
- README documents "Hermes for PopClip" extension that sends selected text to a Hermes conversation
- Requirements: macOS 13.5+, PopClip 2026.7 (build 5992)+, Hermes with API server
- Extension is a folder (Hermes.popclipext) with Config.plist and JavaScript; no compilation needed
- No background service; single PopClip JavaScript action; API key stored in login keychain
- Default API server port 8642; send mode POST /v1/runs, ask mode POST /v1/chat/completions
- Request headers: Authorization Bearer API_SERVER_KEY, Idempotency-Key, optional X-Hermes-Session-Key
- URL validation allows plain http only for localhost or numeric IP (macOS ATS)
- PopClip requires Accessibility permission to read selected text

## Concepts
- PopClip extension
- Hermes API server
- macOS Accessibility permission

## Files
- `/home/davec/.hermes/kanban/attachments/t_025d5325/README.md`

_Importance: 4 · Confidence: 1_
