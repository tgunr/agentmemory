---
type: Search
title: Searched desktop source for external editor launch references
description: No relevant "open with editor" implementation found in non-test TypeScript files
resource: agentmemory://observation/obs_mxyhh2mp_0d7158dbeef3
tags: ["desktop app", "external editor", "code search", "search"]
timestamp: 2026-12-22T09:10:27.217203+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A broad grep across non-test TypeScript and TSX files in the desktop app did not find an implementation for opening files with an external editor. The returned matches were incidental uses of "code" and unrelated editor-like wording, so the feature likely lives elsewhere or is not implemented in this source tree.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/src
- Pattern searched for open with, openWith, external editor, code --, 'code', and "code" references
- Results were unrelated matches such as status codes, syntax highlighting, and UI state
- Command exited with status 0 and no error

## Concepts
- desktop app
- external editor
- code search

_Importance: 2 · Confidence: 1_
