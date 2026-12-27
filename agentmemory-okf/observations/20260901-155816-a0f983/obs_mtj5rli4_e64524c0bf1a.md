---
type: CommandRun
title: Grep for search/api/path/memory references in okf_to_agentmemory.py
description: Inspect endpoints, bundle/state paths, and memory build logic
resource: agentmemory://observation/obs_mtj5rli4_e64524c0bf1a
tags: ["agentmemory migration", "project path extraction", "dedup-by-search", "commandrun"]
timestamp: 2026-09-01T21:07:20.857612+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

A grep was run to locate search, API, path, and memory-action references in the OKF-to-agentmemory migration script. It confirmed the script's bundle/state defaults, env loading, project path extraction, and memory payload construction entry points.

## Facts
- Script located at ~/.hermes/scripts/okf_to_agentmemory.py
- References POST /agentmemory/search returning results spanning both Hermes and Kilo history
- DEFAULT_BUNDLE is ~/data/consolidated-okf/bundle
- DEFAULT_STATE is ~/data/consolidated-okf/indexed.json
- Loads env from ~/.agentmemory/.env when present
- extract_project_path best-effort parses CWD and Task ID lines
- build_memory constructs payload and returns memory with okf basename key

## Concepts
- agentmemory migration
- project path extraction
- dedup-by-search

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 3 · Confidence: 1_
