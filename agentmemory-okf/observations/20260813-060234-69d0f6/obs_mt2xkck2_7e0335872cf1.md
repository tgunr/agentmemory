---
type: Search
title: Apple Notes search surfaced KILO_API_KEY and credentials
description: Searched notes for "KILO_API_KEY" via mcp__apple_mcp__notes
resource: agentmemory://observation/obs_mt2xkck2_7e0335872cf1
tags: ["API key storage", "credential management", "secret redaction", "search"]
timestamp: 2026-08-21T12:33:26.927796+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook observed an Apple Notes keyword search for "KILO_API_KEY". The search returned notes containing API keys, Hugging Face tokens, and email addresses, with secret values redacted. This shows credentials are stored in Apple Notes and discoverable via full-text search.

## Facts
- Tool mcp__apple_mcp__notes executed a search with searchText "KILO_API_KEY"
- Result contained KILO_API_KEY, HUGGINGFACE_TOKENS, and email addresses davec@mac.com and davec@polymicro.net
- Secret values in the notes were redacted as [REDACTED_SECRET]

## Concepts
- API key storage
- credential management
- secret redaction

## Files
- `Apple Notes (mcp__apple_mcp__notes)`

_Importance: 5 · Confidence: 1_
