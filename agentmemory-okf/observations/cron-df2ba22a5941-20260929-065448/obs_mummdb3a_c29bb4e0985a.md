---
type: FileRead
title: Read okf_to_agentmemory.py script
description: Inspecting indexing script for OKF conversation bundles
resource: agentmemory://observation/obs_mummdb3a_c29bb4e0985a
tags: ["AgentMemory integration", "OKF conversation bundle", "idempotent indexing", "metadata extraction", "unified search", "fileread"]
timestamp: 2026-09-29T11:55:08.516359+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260929_065448
importance: 5
confidence: 1
---
# Summary

The user is inspecting a Python utility designed to migrate/index conversation history from OKF bundles into AgentMemory. This allows for unified searching across different source histories like Hermes and Kilo.

## Facts
- The script indexes consolidated OKF (.md) conversation bundles into a local AgentMemory instance at :3111.
- It uses a local state file (indexed.json) to maintain idempotency by tracking file mtimes.
- Conversations are tagged with source (e.g., hermes, kilo) and project paths in the 'concepts' field for scoped retrieval.
- It uses a throttling mechanism (sleeps) to avoid overwhelming the AgentMemory consolidation layer.
- The script extracts project context via CWD markers or frontmatter metadata.

## Concepts
- AgentMemory integration
- OKF conversation bundle
- idempotent indexing
- metadata extraction
- unified search

## Files
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
