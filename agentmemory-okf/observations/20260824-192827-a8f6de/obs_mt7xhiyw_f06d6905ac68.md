---
type: CommandRun
title: Dry-run of diskclean.sh to preview deletable disk space
description: Preview of cleanup targets on macOS home directory
resource: agentmemory://observation/obs_mt7xhiyw_f06d6905ac68
tags: ["disk cleanup script", "dry-run preview", "npm cache purge", "node_modules removal", "build output cleanup", "commandrun"]
timestamp: 2026-08-25T00:30:06.146828+00:00
source: agentmemory
session_id: 20260824_192827_a8f6de
importance: 4
confidence: 1
---
# Summary

The agent ran a dry-run of a custom disk cleanup script (~/bin/diskclean.sh) to preview which paths would be deleted and how much space would be reclaimed. No files were actually deleted; the report shows multi-gigabyte savings available mainly from Rust target dirs, npm/pip caches, logs, and many node_modules trees. This informs a decision about whether to run the real clean, and which caches are safe to purge.

## Facts
- Command: ~/bin/diskclean.sh clean --dry-run (timeout 60s)
- Script outputs list of [DRY RUN] Would delete entries with path, size in MB, and category
- Largest targets: ~/AI-Prompt-Vault/src-tauri/target (3641MB, build_output), ~/.npm/_cacache (3618MB, npm cache), ~/Library/Logs (2994MB, logs)
- Large node_modules targets: ~/MCP_Local/agentmemory/node_modules (2928MB), ~/.hermes-fresh/hermes-agent/node_modules (1046MB), ~/.hermes-agent-source and ~/MCP_Local/docmost-mcp variants
- Many cached npx installs under ~/.npm/_npx/<hash>/node_modules ranging 83MB–973MB
- Categories observed: build_output, npm_yarn_pnpm_cache, logs, node_modules, pip_cache
- Other notable caches: ~/Library/Caches/pip (1360MB), ~/.bun/install/cache (next, mermaid, lucide-solid dist dirs), ~/.cache/kilo, ~/.mintlify/mint/node_modules
- Output was truncated; ~/.pyenv/versions/3.13.2 entry partially shown

## Concepts
- disk cleanup script
- dry-run preview
- npm cache purge
- node_modules removal
- build output cleanup

## Files
- `~/bin/diskclean.sh`
- `/Users/davec/AI-Prompt-Vault/src-tauri/target`
- `/Users/davec/.npm/_cacache`
- `/Users/davec/Library/Logs`
- `/Users/davec/MCP_Local/agentmemory/node_modules`
- `/Users/davec/Library/Caches/pip`

_Importance: 4 · Confidence: 1_
