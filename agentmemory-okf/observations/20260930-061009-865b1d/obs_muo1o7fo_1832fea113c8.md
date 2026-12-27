---
type: FileRead
title: Read connection-display.ts utility module
description: Desktop app connection display helpers (sort, search, endpoint, tooltip)
resource: agentmemory://observation/obs_muo1o7fo_1832fea113c8
tags: ["connection display utilities", "Intl.Collator sorting", "text normalization search", "fileread"]
timestamp: 2026-09-30T11:51:17.409265+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read the desktop connection display helper module. It provides sorting (local anchored, then collated label/id), fuzzy-ish multi-token search over non-secret connection fields, endpoint formatting for ssh vs url connections, and tooltip generation. No secrets or credentials present.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts
- Exports CONNECTION_SEARCH_THRESHOLD = 8
- sortConnectionsForDisplay anchors local-kind connections first, then sorts by label then id using Intl.Collator (numeric, base sensitivity)
- connectionMatchesQuery normalizes query into whitespace-separated needles and checks all are substrings of a normalized haystack of label/kind/url/host/user/port/org/remoteProfile/aliases
- connectionEndpoint returns user@host:port for ssh connections (null if no host), otherwise trimmed url or null
- connectionTooltip returns "label\nendpoint" when endpoint exists, else just label
- normalizeSearchText applies NFKD normalization, strips combining marks, and lowercases via toLocaleLowerCase

## Concepts
- connection display utilities
- Intl.Collator sorting
- text normalization search

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts`

_Importance: 3 · Confidence: 1_
