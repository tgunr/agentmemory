---
type: FileRead
title: Read disk cleanup dry-run report
description: Spillover file contains a dry-run list of large directories and caches that would be deleted
resource: agentmemory://observation/obs_mt7xhy4o_d068d616b83a
tags: ["disk cleanup", "dry run", "cache pruning", "node_modules", "build artifacts", "npm/pip caches", "fileread"]
timestamp: 2026-08-25T00:30:25.797389+00:00
source: agentmemory
session_id: 20260824_192827_a8f6de
importance: 2
confidence: 1
---
# Summary

The agent read a spillover log containing a dry-run cleanup plan for large caches and build directories. The report shows intended deletions only, so it is useful for reviewing disk reclamation targets but does not indicate that anything was removed.

## Facts
- The read file was ~/.hermes/cache/spillover/call_5a1da3d338354eb3be901527.txt.
- The content is a JSON wrapper containing output from a disk cleanup dry run; no deletions were executed.
- Would delete /Users/davec/AI-Prompt-Vault/src-tauri/target (3641MB, build_output).
- Would delete /Users/davec/.npm/_cacache (3618MB, npm_yarn_pnpm_cache).
- Would delete /Users/davec/Library/Logs (2994MB, logs).
- Would delete /Users/davec/MCP_Local/agentmemory/node_modules (2928MB, node_modules).
- Would delete /Users/davec/Library/Caches/pip (1360MB, pip_cache).
- Would delete /Users/davec/.hermes-fresh/hermes-agent/node_modules (1046MB, node_modules).
- Additional listed entries include multiple npm/_npx node_modules directories, other node_modules, build_output, logs, and pip cache paths; the report text was truncated.

## Concepts
- disk cleanup
- dry run
- cache pruning
- node_modules
- build artifacts
- npm/pip caches

## Files
- `~/.hermes/cache/spillover/call_5a1da3d338354eb3be901527.txt`

_Importance: 2 · Confidence: 1_
