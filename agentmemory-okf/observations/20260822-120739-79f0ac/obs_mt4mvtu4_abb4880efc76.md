---
type: file_edit
title: Canonicalized quick_commands across Hermes configs
description: Python script rewrote the quick_commands section in 10 Hermes YAML files (main + 9 profiles) to one 12-entry block
resource: agentmemory://observation/obs_mt4mvtu4_abb4880efc76
tags: ["Hermes agent configuration", "YAML quick_commands section", "profile configs", "config normalization/migration", "exec shell command wrappers", "file_edit"]
timestamp: 2026-08-22T17:09:59.113000+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 6
confidence: 1
---
# Summary

A Python script replaced the quick_commands YAML section in the main Hermes config and all 9 profile configs with a single canonical 12-command block, consolidating previously divergent command lists. This normalizes shell wrappers (router, classify/optimize, session transfer/merge/move, project helpers, action, AgentMemory am, llamacpp-swap) across every profile. The bulk rewrite succeeded cleanly with exit code 0 and no skipped files.

## Facts
- The script defined a CANONICAL quick_commands block with 12 exec-type entries: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap.
- Targets were ~/.hermes/config.yaml plus 9 profile configs under ~/.hermes/profiles/ (ai, cc, default, develop, ollama, personal, ranch, shop, systems).
- Parsing found the quick_commands section by locating a line starting with quick_commands: and ending at the next non-indented top-level key with a colon, or EOF; section text was then replaced via line split/join and files rewritten.
- Results per file: /Users/davec/.hermes/config.yaml lines 649-681 (26 old entries → 12); profiles/ai lines 172-199 (23 → 12); profiles/cc 585-622 (33 → 12); profiles/default 3-28 (18 → 12); profiles/develop 597-634 (33 → 12); profiles/ollama 573-595 (18 → 12); profiles/personal 583-626 (33 → 12); profiles/ranch 583-608 (18 → 12); profiles/shop 604-647 (33 → 12); profiles/systems 600-622 (18 → 12).
- Exit code 0, duration 0.04s, all 10 files reported OK; no SKIP entries.

## Concepts
- Hermes agent configuration
- YAML quick_commands section
- profile configs
- config normalization/migration
- exec shell command wrappers

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 6 · Confidence: 1_
