---
type: CommandRun
title: Disk cleanup dry-run analysis: 26.49 GB deletable across 1537 items
description: Parsed /tmp/diskclean_dryrun.txt with a Python regex script to total and categorize proposed deletions
resource: agentmemory://observation/obs_mt7xj8bi_673b9ad33c40
tags: ["disk cleanup dry-run", "node_modules", "build output directories", "package manager caches (npm/yarn/pnpm/pip/pipx)", "Python regex parsing", "macOS filesystem paths", "commandrun"]
timestamp: 2026-08-25T00:31:25.658535+00:00
source: agentmemory
session_id: 20260824_192827_a8f6de
importance: 5
confidence: 1
---
# Summary

A Python script executed via execute_code parsed a disk-cleanup dry-run report from /tmp/diskclean_dryrun.txt, matching entries by size and category. It aggregated 26.49 GB of proposed deletions, dominated by node_modules, build outputs, and caches, which informs which cleanup targets are safe to prioritize.

## Facts
- Total lines: 1538; 1537 parsed successfully, 1 unparsed
- Total deletable size: 27,122 MB = 26.49 GB
- By category: node_modules 12,691 MB (12.4 GB), build_output 4,697 MB (4.6 GB), npm_yarn_pnpm_cache 3,618 MB (3.5 GB), logs 2,994 MB (2.9 GB), python_cache 1,722 MB (1.7 GB), pip_cache 1,360 MB (1.3 GB), go_cache 36 MB, pytest_cache 4 MB
- Largest single items: /Users/davec/AI-Prompt-Vault/src-tauri/target (3,641 MB, build_output), /Users/davec/.npm/_cacache (3,618 MB), /Users/davec/Library/Logs (2,994 MB), /Users/davec/MCP_Local/agentmemory/node_modules (2,928 MB), /Users/davec/Library/Caches/pip (1,360 MB), /Users/davec/.hermes-fresh/hermes-agent/node_modules (1,046 MB)
- Many node_modules are in ~/.npm/_npx/<hash>/node_modules directories (multiple ~100–973 MB entries) and build outputs in ~/.bun/install/cache and VS Code/kilo extension dist folders
- System is macOS with home directory /Users/davec; script used regex r'\[DRY RUN\] Would delete: (.+?) \((\d+)MB, (\w+)\)$'

## Concepts
- disk cleanup dry-run
- node_modules
- build output directories
- package manager caches (npm/yarn/pnpm/pip/pipx)
- Python regex parsing
- macOS filesystem paths

## Files
- `/tmp/diskclean_dryrun.txt`

_Importance: 5 · Confidence: 1_
