---
type: CommandRun
title: Analyzed disk cleanup dry run by top path prefixes
description: Script parsed /tmp/diskclean_dryrun.txt to rank deletion candidates by size and item count
resource: agentmemory://observation/obs_mt7xjt4t_5fdaf63677ca
tags: ["disk cleanup", "dry run", "path prefix grouping", "Python regex parsing", "storage usage analysis", "commandrun"]
timestamp: 2026-08-25T00:31:52.634675+00:00
source: agentmemory
session_id: 20260824_192827_a8f6de
importance: 4
confidence: 1
---
# Summary

A Python code execution analyzed a disk-cleanup dry-run report by parsing deletion candidates and ranking top-level path groups. The report shows large cached or package directories, especially npm, Library, AI-Prompt-Vault, and MCP_Local, plus high-item-count directories such as .pyenv and .hermes. This helps prioritize cleanup targets while distinguishing large total size from many small files.

## Facts
- Execution succeeded with exit code 0 after 10.9 seconds.
- Script read /tmp/diskclean_dryrun.txt and parsed nonempty lines matching [DRY RUN] Would delete: path (MB, category).
- It grouped candidates by first three path components after the leading slash, or full path if shorter, summing item counts and MB, then sorted by total MB descending.
- Largest group was Users/davec/.npm with 9,577 MB across 63 items.
- Next were Users/davec/Library at 4,354 MB across 3 items and Users/davec/AI-Prompt-Vault at 3,737 MB across 2 items.
- Users/davec/MCP_Local accounted for 3,505 MB across 122 items, followed by Users/davec/.hermes-fresh at 1,438 MB across 97 items.
- High item-count groups included Users/davec/.pyenv at 693 MB across 441 items, Users/davec/.hermes at 554 MB across 151 items, and Users/davec/.venv at 231 MB across 226 items.
- Other notable groups included Users/davec/.bun 604 MB across 15 items, Users/davec/.local 488 MB across 40 items, and Users/davec/.platformio 126 MB across 122 items.

## Concepts
- disk cleanup
- dry run
- path prefix grouping
- Python regex parsing
- storage usage analysis

## Files
- `/tmp/diskclean_dryrun.txt`

_Importance: 4 · Confidence: 1_
