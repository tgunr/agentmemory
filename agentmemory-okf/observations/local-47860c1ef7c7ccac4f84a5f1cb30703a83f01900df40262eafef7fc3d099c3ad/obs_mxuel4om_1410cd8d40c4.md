---
type: FileRead
title: Read PopClip Hermes extension README documentation
description: Configuration and usage guide for Hermes-PopClip integration
resource: agentmemory://observation/obs_mxuel4om_1410cd8d40c4
tags: ["PopClip Hermes integration", "API key keychain storage", "send/ask actions", "conversation key", "fileread"]
timestamp: 2026-12-19T12:38:32.950325+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 3
confidence: 1
---
# Summary

A documentation file for the PopClip Hermes extension was read, revealing configuration options, send/ask workflow details, API endpoints, and security practices. The content shows how the Mac extension sends selected or clipboard text to a Hermes server via authenticated HTTP requests, with optional conversation persistence.

## Facts
- Tool read_file successfully read /home/davec/.hermes/kanban/workspaces/t_73196033/popclip-hermes/README.md
- Documentation covers optional model, provider, and timeoutSeconds configuration with 15s send and 120s ask defaults
- Send uses POST /v1/runs with input text; Ask uses POST /v1/chat/completions with messages and stream false
- Conversation key (e.g., popclip:hermes) enables persistent Hermes conversations across invocations
- Security notes: API key stored in keychain, no local storage, clipboard read-only for input

## Concepts
- PopClip Hermes integration
- API key keychain storage
- send/ask actions
- conversation key

## Files
- `/home/davec/.hermes/kanban/workspaces/t_73196033/popclip-hermes/README.md`

_Importance: 3 · Confidence: 1_
