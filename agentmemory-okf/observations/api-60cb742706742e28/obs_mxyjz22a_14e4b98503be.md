---
type: FileRead
title: Hermes PopClip README security and troubleshooting details
description: Continuation of /home/davec/.hermes/kanban/attachments/t_025d5325/README.md from line 261
resource: agentmemory://observation/obs_mxyjz22a_14e4b98503be
tags: ["PopClip extension", "Hermes API", "security and privacy", "prompt injection", "troubleshooting", "fileread"]
timestamp: 2026-12-22T10:20:25.522791+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

The README's security section emphasizes keychain storage, minimal data transmission, no local storage, redacted logging, HTTPS requirements, and prompt-injection precautions. Its troubleshooting section explains how to enable extension debug output and lists checks for a missing Hermes action.

## Facts
- The API key grants Hermes agent access; it must be kept in the keychain and not pasted into chats, screenshots, or shell history.
- Only selected or clipboard text is sent as chat content; no app name, window title, URL, or clipboard history is sent.
- The extension keeps no local copy and does not write files.
- Clipboard input is read-only except Ask reply copy-to-clipboard and paste-into-app actions.
- Debug logging is redacted to method, URL, body length, and auth status; API key and text are never logged.
- Use https for non-loopback hosts; plain http is accepted only for localhost and numeric IPs due to macOS ATS.
- Selected or copied text may contain prompt injection; prefer a restricted Hermes profile and do not auto-approve tool calls.
- A failed request leaves the selection and clipboard untouched.
- Troubleshooting enables PopClip debug output with defaults write com.pilotmoon.popclip EnableExtensionDebug -bool YES.
- The action is declared with requirements: [], so it should appear even without a selection.

## Concepts
- PopClip extension
- Hermes API
- security and privacy
- prompt injection
- troubleshooting

## Files
- `/home/davec/.hermes/kanban/attachments/t_025d5325/README.md`

_Importance: 3 · Confidence: 1_
