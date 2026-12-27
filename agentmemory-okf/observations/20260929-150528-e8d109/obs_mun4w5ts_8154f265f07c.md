---
type: CommandRun
title: Read English i18n remote override and status strings
description: Terminal sed view of en.ts lines 3193-3215 in the Hermes desktop app
resource: agentmemory://observation/obs_mun4w5ts_8154f265f07c
tags: ["i18n", "localization", "TypeScript", "remote host connection", "session status messaging", "commandrun"]
timestamp: 2026-09-29T20:33:41.245693+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A terminal command inspected a slice of the desktop app's English localization file, exposing UI copy for remote host connection and session status messaging. This is relevant for understanding localization strings and remote configuration behavior in the Hermes desktop codebase.

## Facts
- Command was sed -n '3193,3215p' /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts and exited 0.
- The excerpt defines allProjects as 'All projects' and newProject as 'New project…'.
- The status block provides count-aware strings for unread, needsInput, and working sessions, including singular and plural forms.
- The remoteOverride block defines menu item, badge, title, description, URL and token labels/placeholders, an invalid URL message, a saved-token hint, and a plaintext opt-in warning for systems without secure key storage.
- Remote override details include 'Connect to a remote host…', 'Runs on ${host}', 'Connect ${profile} to a remote host', description text saying sessions in this profile run on the remote Hermes instead of this computer, 'Remote address', placeholder 'https://hermes.example.com', invalid input 'Enter a full address starting with http:// or https://', 'Access token', placeholder 'Paste the remote session token', and hint 'A token is already saved. Leave blank to keep it.'.

## Concepts
- i18n
- localization
- TypeScript
- remote host connection
- session status messaging

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
