---
type: FileRead
title: INTEGRATION.md structure and section map
description: Mapped the PopClip-Hermes integration contract document in the popclip-hermes workspace
resource: agentmemory://observation/obs_mxubopfi_c583e266b40e
tags: ["PopClip integration", "Hermes API", "endpoint URL template", "payload contract", "clipboard fallback", "authentication", "error handling", "fileread"]
timestamp: 2026-12-19T11:17:20.958617+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

The command inspected INTEGRATION.md to map its documentation structure for the PopClip-Hermes integration. The file defines the integration contract across endpoints, authentication, payload types, error handling, fallback behavior, security, and remaining implementation unknowns. This provides a concise reference for implementing or reviewing the integration.

## Facts
- INTEGRATION.md contains 359 lines and was inspected for its heading structure
- The document has 12 numbered top-level sections covering decision summary, verified Hermes facts, endpoint URL template and config keys, authentication, payload contract, success/error handling, clipboard fallback, PopClip implementation notes, deep link alternative, security notes, configurable unknowns, and references
- Section 5 defines three payload variants: 5.1 send (default, append to a conversation, non-blocking), 5.2 ask (synchronous answer), and 5.3 continuing a specific conversation, plus 5.4 adapter envelope for fallback/mock only
- Section 6 includes a status table at line 218 and error-handling rules at line 241
- Section 11 is a configurable unknowns/implementation checklist, and Section 12 is references as the source of truth

## Concepts
- PopClip integration
- Hermes API
- endpoint URL template
- payload contract
- clipboard fallback
- authentication
- error handling

## Files
- `/home/davec/.hermes/kanban/workspaces/t_1d79f8ff/popclip-hermes/INTEGRATION.md`

_Importance: 2 · Confidence: 1_
