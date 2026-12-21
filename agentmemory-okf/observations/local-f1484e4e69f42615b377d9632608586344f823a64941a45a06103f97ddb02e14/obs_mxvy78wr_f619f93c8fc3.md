---
type: CommandRun
title: Patched Hermes config files to migrate standalone.mjs path
description: Replaced /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs with /Volumes/AI/agentmemory/dist/standalone.mjs across root and profile configs
resource: agentmemory://observation/obs_mxvy78wr_f619f93c8fc3
tags: ["config patching", "path migration", "backup-and-replace pattern", "commandrun"]
timestamp: 2026-12-20T14:35:23.739745+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A Python script migrated the standalone.mjs path from /Users/davec/MCP_Local/... to /Volumes/AI/... in the root Hermes config and all eight profile configs. Each file was backed up with a timestamped .bak-am suffix before being overwritten. Post-patch verification showed every file still references MCP_Local, confirming the replacement succeeded across the board.

## Facts
- Tool: execute_code, duration 855ms, status ok, exit code 0
- Files patched: /Users/davec/.hermes/config.yaml plus 9 profile config.yaml files under /Users/davec/.hermes/profiles/*/
- Profiles affected: ctc, default, desktop, develop, documents, free, mini, systems
- Backups created with suffix .bak-am-{timestamp} before each write
- Verification confirmed all 10 files still contain "MCP_Local" after replacement
- Script copied each file, performed string replacement, and wrote back in place

## Concepts
- config patching
- path migration
- backup-and-replace pattern

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ctc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/desktop/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/documents/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`
- `/Users/davec/.hermes/profiles/mini/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
