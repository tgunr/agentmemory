---
type: FileRead
title: Known-good iii-config.yaml template for agent-memory-infrastructure
description: references/iii-config-template.md from agent-memory-infrastructure skill
resource: agentmemory://observation/obs_mwuscx1j_67e43b42bbe2
tags: ["iii-config.yaml", "agent memory infrastructure", "launchd wrapper PATH", "fileread"]
timestamp: 2026-11-24T14:24:22.087229+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

Read the reference template documenting the known-good iii-config.yaml for the agent-memory infrastructure. It lists all worker configurations and operational notes including the untracked-file caveat and Node version PATH ordering requirement.

## Facts
- Config defines workers: iii-http on 127.0.0.1:3111 with CORS for localhost ports 3111/3113; iii-state kv file_based at ./data/state_store.db; iii-queue builtin; iii-pubsub local; iii-cron kv; iii-stream on 127.0.0.1:3112 kv file_based at ./data/stream_store; iii-observability enabled with memory exporter, sampling 0.1; iii-exec watches src/**/*.ts and runs node dist/index.mjs
- File is untracked; git checkout in ~/MCP_Local/agentmemory removes it, must restore from template after version switch
- Wrapper script ~/.agentmemory/launchd-wrapper.sh must set PATH to Node 22 (.hermes/node/bin) before Node 26 (Homebrew)
- stateBackend defaults to file; file_path relative to plist WorkingDirectory /Users/davec/data/agentmemory

## Concepts
- iii-config.yaml
- agent memory infrastructure
- launchd wrapper PATH

## Files
- `references/iii-config-template.md`

_Importance: 4 · Confidence: 1_
