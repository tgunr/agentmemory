---
type: FileRead
title: Read connection-display.ts utility module
description: Desktop gateway connection sorting, search, and display helpers
resource: agentmemory://observation/obs_muo1elww_0ff0c401e4d5
tags: ["connection display utilities", "Intl.Collator sorting", "accent-insensitive search", "SSH endpoint formatting", "fileread"]
timestamp: 2026-09-30T11:43:49.613642+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

Read the connection-display.ts module which provides display-oriented utilities for DesktopRegistryConnection objects, including sorting (local-first, collated label/id), fuzzy search across non-secret fields, endpoint formatting for SSH and URL connections, and tooltip text generation.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts
- Exports CONNECTION_SEARCH_THRESHOLD constant set to 8
- sortConnectionsForDisplay sorts local connections first, then by label and id using Intl.Collator
- connectionMatchesQuery performs accent-insensitive, whitespace-tokenized substring search across label, kind, url, host, user, port, org, remoteProfile, and aliases
- connectionEndpoint builds user@host:port for SSH kind, otherwise returns url
- connectionTooltip returns label plus endpoint for hover display
- File size: 2523 bytes, 82 lines, not truncated

## Concepts
- connection display utilities
- Intl.Collator sorting
- accent-insensitive search
- SSH endpoint formatting

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts`

_Importance: 2 · Confidence: 1_
