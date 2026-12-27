---
type: CommandRun
title: Inspect line 96 auth header in hermes-client.js
description: Read line 96 of the Hermes Popclip client to verify the Bearer API key header.
resource: agentmemory://observation/obs_mxuctxia_d0ee356fc1af
tags: ["HTTP Authorization header", "Bearer token", "JavaScript template literals", "API key configuration", "Popclip extension", "Hermes client", "commandrun"]
timestamp: 2026-12-19T11:49:24.322744+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 2
confidence: 1
---
# Summary

The terminal command inspected line 96 of the Hermes Popclip client library to confirm how the HTTP Authorization header is constructed. The output was successful and shows a Bearer token built from settings.apiKey, which is useful for understanding the extension's API authentication format.

## Facts
- Ran in /home/davec/.hermes/kanban/workspaces/t_910c8483 with: cd /home/davec/.hermes/kanban/workspaces/t_910c8483 && sed -n '96p' Hermes.popclipext/lib/hermes-client.js | od -c | head -5.
- Command exited 0 with status ok and no error message.
- Line 96 contains an Authorization header whose value is displayed as `Bearer ${settings.apiKey}` using a template literal, so the API key comes from settings.apiKey.
- The od -c output shows the line as byte/character data beginning with Authorization:.

## Concepts
- HTTP Authorization header
- Bearer token
- JavaScript template literals
- API key configuration
- Popclip extension
- Hermes client

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js`

_Importance: 2 · Confidence: 1_
