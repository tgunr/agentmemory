---
type: file_edit
title: Updated README project layout table
description: Added Reddit module and test entries to README.md layout section
resource: agentmemory://observation/obs_mxw29oiw_f1dfa0519b8e
tags: ["documentation layout", "README project structure", "file_edit"]
timestamp: 2026-12-20T16:29:15.752081+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 3
confidence: 1
---
# Summary

A patch tool updated the README.md layout table to include documentation and source entries for the Reddit collector module and its tests, completing the project layout reference.

## Facts
- Tool: patch applied to /home/davec/.hermes/kanban/workspaces/t_c9a13b5c/README.md
- Added row: docs/REDDIT.md - Reddit collector docs (CLI, filters, item contract, JSONL/state, retries, API)
- Added row: opportunity_scanner/reddit.py - Reddit collector via python -m opportunity_scanner.reddit
- Added row: tests/test_reddit.py - Reddit collector tests (normalization, filters, dedupe, retries, local HTTP end-to-end)
- Patch succeeded; lint skipped for .md files; no errors

## Concepts
- documentation layout
- README project structure

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/README.md`

_Importance: 3 · Confidence: 1_
