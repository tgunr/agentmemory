---
type: FileRead
title: Read okf_to_agentmemory.py — OKF bundle indexer script
description: Python script indexing consolidated OKF conversation bundles into AgentMemory
resource: agentmemory://observation/obs_mti5uwsd_a13773511eed
tags: ["AgentMemory integration", "OKF conversation bundle", "idempotent indexing", "memory consolidation", "fileread"]
timestamp: 2026-09-01T04:22:09.272060+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 6
confidence: 1
---
# Summary

The script is an idempotent indexer that pushes OKF markdown conversation docs into the local AgentMemory instance, enabling cross-source (Hermes + Kilo) search. It uses a state file to skip unchanged docs by mtime and throttles writes to protect AM's fragile consolidation layer.

## Facts
- File: /Users/davec/.hermes/scripts/okf_to_agentmemory.py
- Reads every *.md doc in the consolidated OKF bundle and POSTs each conversation to local AgentMemory (:3111) as a memory
- Memories tagged with source (hermes|kilo) and project; single search returns results spanning both Hermes and Kilo history
- Idempotent: stable external id `okf:<relative-filename>` stored in concepts; state file tracks indexed ids and skips unchanged (by mtime) docs
- Throttled writes to avoid hammering AM consolidation layer
- Source isolation: concepts always include `okf`, `okf-hermes`/`okf-kilo`, and project path if extractable
- KNOWN_SOURCES: hermes, kilo, abacus, grok, chatgpt, claude
- Functions: load_secret (reads ~/.agentmemory/.env, takes LAST AGENTMEMORY_SECRET= line), parse_frontmatter, extract_project (from CWD or Task ID), detect_source (filename prefix then frontmatter fallback)
- Defaults: bundle ~/data/consolidated-okf/bundle, state ~/data/consolidated-okf/indexed.json, url http://localhost:3111
- Requires AM up and AGENTMEMORY_SECRET

## Concepts
- AgentMemory integration
- OKF conversation bundle
- idempotent indexing
- memory consolidation

## Files
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 6 · Confidence: 1_
