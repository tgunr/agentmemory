---
type: Search
title: Search found merge, overlay, and quick_commands patterns in Hermes agent codebase
description: Searched *.py for quick_commands|def load_config|merge|profiles.*config|overlay
resource: agentmemory://observation/obs_mta0epdd_c8ecad686fe6
tags: ["FTS5 incremental merge", "configuration overlay", "quick_commands", "merge function", "search"]
timestamp: 2026-08-26T11:27:25.677959+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 4
confidence: 1
---
# Summary

The search across the Hermes agent codebase identified multiple implementations of merge and overlay patterns: FTS index merging in hermes_state_search.py, configuration overlay application in hermes_time.py and hermes_logging.py, recursive dictionary merging in utils.py, and quick_commands configuration loading in tui_gateway/methods_tools.py. This reveals the codebase uses overlays for configuration management and FTS5 incremental merges for search index maintenance.

## Facts
- 30 total matches found across 5 Python files
- hermes_state_search.py contains FTS5 incremental merge logic (_try_incremental_merge_fts, _merge_fts_incrementally) with usermerge floor of 2
- hermes_time.py line 70 and hermes_logging.py line 788 call apply_managed_overlay(cfg)
- utils.py defines recursive _merge function for CommentedMap at line 698
- tui_gateway/methods_tools.py loads quick_commands config at lines 328, 352, 463 and references merge-updates AGENTS.md at line 616

## Concepts
- FTS5 incremental merge
- configuration overlay
- quick_commands
- merge function

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_search.py`
- `/Users/davec/.hermes/hermes-agent/hermes_time.py`
- `/Users/davec/.hermes/hermes-agent/hermes_logging.py`
- `/Users/davec/.hermes/hermes-agent/utils.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
