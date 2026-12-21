---
type: Observation
title: Reviewed disk-cleanup dry run for Hermes cache directories
description: Analyzed /tmp/diskclean_dryrun.txt to flag potentially sensitive deletion targets
resource: agentmemory://observation/obs_mt7xkb42_5c4d734d31ef
tags: ["disk cleanup dry run", "Python regex parsing", "sensitive path filtering", "node_modules cache", "Python __pycache__ and pytest cache", "observation"]
timestamp: 2026-08-25T00:32:15.933927+00:00
source: agentmemory
session_id: 20260824_192827_a8f6de
importance: 3
confidence: 1
---
# Summary

A disk-cleanup dry-run report was parsed to identify deletion candidates under sensitive user directories. The analysis showed mostly node_modules and Python bytecode/cache directories, but no files were actually deleted. This helps decide which caches are safe to remove before running a real cleanup.

## Facts
- Python script read /tmp/diskclean_dryrun.txt and parsed lines matching [DRY RUN] Would delete: path (MB, category) with a regex.
- Sensitive prefixes checked included /Users/davec/.hermes/, .startup, .pyenv, .venv, .config, .cache, .local/, Camera Grid, .platformio, .hermes-agent-local, and .hermes-venv.
- Largest hits in the .hermes section were /Users/davec/.hermes/profiles/ai/lsp/node_modules (102 MB), /Users/davec/.hermes/lsp/node_modules (100 MB), /Users/davec/.hermes/.kilo/node_modules (61 MB), /Users/davec/.hermes/profiles/cc/lsp/node_modules (52 MB), /Users/davec/.hermes/profiles/ollama/lsp/node_modules (51 MB), and /Users/davec/.hermes/profiles/systems/lsp/node_modules (34 MB).
- Also listed small Python __pycache__ and .pytest_cache directories under hermes-agent venvs, mostly 1-4 MB each, including telegram, rich, aiohttp, PIL, tornado, edge_tts, httpx_sse, and pytest cache.
- Output was truncated after the .hermes entries, so remaining sensitive prefixes were not visible.

## Concepts
- disk cleanup dry run
- Python regex parsing
- sensitive path filtering
- node_modules cache
- Python __pycache__ and pytest cache

## Files
- `/tmp/diskclean_dryrun.txt`

_Importance: 3 · Confidence: 1_
