---
type: FileRead
title: Read connection-display.ts utility module
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts
resource: agentmemory://observation/obs_muo11cdi_40e3ed5f816c
tags: ["TypeScript", "connection sorting", "search matching", "Intl.Collator", "NFKD normalization", "desktop registry connection", "fileread"]
timestamp: 2026-09-30T11:33:30.722908+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read the connection-display.ts module which provides sorting, search matching, endpoint extraction, and tooltip generation for desktop gateway connections. This utility handles local-first ordering, fuzzy-searchable non-secret fields, and human-readable endpoint formatting for SSH and URL-based connections.

## Facts
- File contains 82 lines, 2523 bytes, TypeScript
- Exports CONNECTION_SEARCH_THRESHOLD constant set to 8
- sortConnectionsForDisplay sorts local connections first, then by label using Intl.Collator with numeric and base sensitivity, then by id
- connectionMatchesQuery normalizes search text via NFKD, strips marks, lowercases, and matches against label, kind, url, host, user, port, org, remoteProfile, and aliases
- connectionEndpoint returns ssh authority (user@host:port) or url for non-ssh connections
- connectionTooltip returns label plus endpoint for hover display
- Uses DesktopRegistryConnection type from '@/global'

## Concepts
- TypeScript
- connection sorting
- search matching
- Intl.Collator
- NFKD normalization
- desktop registry connection

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts`

_Importance: 4 · Confidence: 1_
