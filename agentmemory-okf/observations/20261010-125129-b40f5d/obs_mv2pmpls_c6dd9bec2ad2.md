---
type: CommandRun
title: Search built desktop dist assets for statusbar item IDs
description: grep for toggleWorkspace in desktop app dist bundles to locate statusbar item id definitions
resource: agentmemory://observation/obs_mv2pmpls_c6dd9bec2ad2
tags: ["statusbar items", "built dist asset inspection", "grep bundle analysis", "toggleWorkspace identifier", "i18n chunk", "commandrun"]
timestamp: 2026-10-10T18:10:44.893632+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

Investigated the built desktop app bundles to find statusbar item IDs related to toggleWorkspace. The identifier appears in both the main index chunk and the i18n chunk, but extracting id:"..." patterns from i18n-BcQqUASK.js yielded nothing, indicating the actual item definitions live in index-C4VYjzSi.js and the i18n bundle only holds the key string.

## Facts
- Command run in /Users/davec/.hermes/hermes-agent/apps/desktop with PATH prepended by /Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin
- Two dist assets match "toggleWorkspace": dist/assets/index-C4VYjzSi.js and dist/assets/i18n-BcQqUASK.js
- First match (head -1) selected was dist/assets/i18n-BcQqUASK.js
- grep -o 'id:"[a-z0-9-]*"' on that i18n chunk produced no matches (zero ids emitted)
- Exit code 0, no command errors

## Concepts
- statusbar items
- built dist asset inspection
- grep bundle analysis
- toggleWorkspace identifier
- i18n chunk

## Files
- `dist/assets/index-C4VYjzSi.js`
- `dist/assets/i18n-BcQqUASK.js`

_Importance: 3 · Confidence: 1_
