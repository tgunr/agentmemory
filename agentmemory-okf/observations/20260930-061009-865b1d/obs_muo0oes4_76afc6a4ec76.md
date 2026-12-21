---
type: FileRead
title: Read connection-display.ts utility module
description: Desktop app connection sorting, search, endpoint, and tooltip helpers
resource: agentmemory://observation/obs_muo0oes4_76afc6a4ec76
tags: ["TypeScript utility functions", "Intl.Collator sorting", "NFKD normalization", "connection search and filtering", "fileread"]
timestamp: 2026-09-30T11:23:27.313880+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read the first 80 lines of connection-display.ts, which contains TypeScript utilities for displaying DesktopRegistryConnection entries: sorting with local-first anchoring, fuzzy search across label/kind/url/host/user/port/org/remoteProfile/aliases, endpoint formatting for SSH and URL connections, and tooltip generation. Output was truncated before the final two lines.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts
- Exports CONNECTION_SEARCH_THRESHOLD = 8
- sortConnectionsForDisplay anchors local connections first, then sorts by label collator and id
- connectionMatchesQuery normalizes query and haystack with NFKD + diacritic stripping + lowercase
- connectionEndpoint builds user@host:port for SSH, otherwise returns trimmed URL
- connectionTooltip generates hover-tip identity starting from connectionEndpoint
- Read was truncated at line 80 of 82 total lines; file size 2523 bytes

## Concepts
- TypeScript utility functions
- Intl.Collator sorting
- NFKD normalization
- connection search and filtering

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts`

_Importance: 3 · Confidence: 1_
