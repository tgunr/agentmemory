---
type: CommandRun
title: Parsed dry-run cleanup output: 25.4 GB across 424 items
description: Aggregated disk-cleanup candidates by category from spillover tool output
resource: agentmemory://observation/obs_mt7xijze_26000ba01338
tags: ["dry-run disk cleanup", "cache and node_modules pruning", "output truncation and spillover files", "regex log parsing", "disk space reclamation", "commandrun"]
timestamp: 2026-08-25T00:30:54.118194+00:00
source: agentmemory
session_id: 20260824_192827_a8f6de
importance: 5
confidence: 1
---
# Summary

A Python script parsed a spilled-over "DRY RUN" deletion listing for a disk cleanup, tallying every "Would delete: path (NMB, category)" entry and grouping by category. The results show 25.4 GB reclaimable from 424 items, dominated by node_modules (12.7 GB), build_output (4.7 GB), and npm/yarn/pnpm caches (3.6 GB). Because the source output was truncated mid-line, the real total exceeds this figure and re-running the cleanup listing without truncation is advisable.

## Facts
- Input read from /Users/davec/.hermes/cache/spillover/call_5a1da3d338354eb3be901527.txt (JSON with 'output' field)
- Total non-empty dry-run lines: 427; successfully parsed: 424; 3 UNPARSED lines caused by output truncation markers ("[DRY R..." and "... [OUTPUT TRUNCATED - 139,737 chars omitted out of 189,662 total] ..." and "__ (1MB, python_cache)")
- Regex used: \[DRY RUN\] Would delete: (.+?) \((\d+)MB, (\w+)\)$
- Total parsed size: 25,981 MB = 25.4 GB
- Category breakdown (MB): node_modules 12,683; build_output 4,697; npm_yarn_pnpm_cache 3,618; logs 2,994; pip_cache 1,360; python_cache 592; go_cache 36; pytest_cache 1
- Run succeeded (exit_code 0) in 11.43 seconds, 0 tool calls made
- Caveat: source output was truncated (139,737 of 189,662 chars omitted), so actual totals are likely larger than 25.4 GB

## Concepts
- dry-run disk cleanup
- cache and node_modules pruning
- output truncation and spillover files
- regex log parsing
- disk space reclamation

## Files
- `/Users/davec/.hermes/cache/spillover/call_5a1da3d338354eb3be901527.txt`

_Importance: 5 · Confidence: 1_
