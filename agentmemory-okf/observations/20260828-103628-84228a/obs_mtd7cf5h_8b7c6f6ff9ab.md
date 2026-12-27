---
type: Search
title: Search connection-registry.ts for connection list/registry access patterns
description: Pattern matched 165 results in electron/connection-registry.ts
resource: agentmemory://observation/obs_mtd7cf5h_8b7c6f6ff9ab
tags: ["connection registry", "SSH connection matching", "label uniqueness validation", "search"]
timestamp: 2026-08-28T17:04:54.962645+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

Searched the connection registry implementation for patterns around listing and accessing connections. The file contains logic for resolving connections by explicit id, local kind, SSH target, and legacy URL matching, plus creation-time validation for label uniqueness and length. Output was truncated at 165 matches, so full enumeration requires paging.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts
- 165 total matches; output truncated, more available via offset=50
- registry.connections used with .some (line 272), .filter (lines 276, 306, 353), .find (line 841), .map (line 867)
- Line 275-279: local connections filter; returns single local connection id or null
- Lines 304-310: SSH coarse matching by normalized target; requires exactly one match
- Lines 349-357: URL/legacy matcher fails closed on zero or multiple coarse candidates
- Line 837: connection label max length validation (LABEL_MAX)
- Lines 840-845: label uniqueness enforced via labelKey collision check
- Lines 863-889: connection creation generates id from label and normalizes SSH config

## Concepts
- connection registry
- SSH connection matching
- label uniqueness validation

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts`

_Importance: 4 · Confidence: 1_
