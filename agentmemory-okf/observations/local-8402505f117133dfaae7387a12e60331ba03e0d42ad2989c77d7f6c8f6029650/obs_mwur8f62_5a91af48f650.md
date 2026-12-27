---
type: CommandRun
title: Process check found iii and node dist/index.mjs running
description: pgrep scanned for iii --config and dist/index.mjs processes; launchd wrapper log grep returned empty
resource: agentmemory://observation/obs_mwur8f62_5a91af48f650
tags: ["process monitoring", "pgrep", "launchd wrapper", "Node.js script execution", "commandrun"]
timestamp: 2026-11-24T13:52:52.682991+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A terminal command used pgrep to check for active iii and Node.js processes. It found two matching processes: the iii binary with a YAML config under MCP_Local/agentmemory and a Node.js process executing dist/index.mjs. The subsequent inspection of ~/.agentmemory/launchd-wrapper.sh for log redirection returned no matching lines.

## Facts
- PID 85907 running /Users/davec/.local/bin/iii --config /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- PID 87237 running node dist/index.mjs
- Command exit code was 0 with no error
- launchd-wrapper.sh grep for log/stderr/stdout produced no output after the ---launchd-wrapper--- marker

## Concepts
- process monitoring
- pgrep
- launchd wrapper
- Node.js script execution

## Files
- `/Users/davec/.local/bin/iii`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `dist/index.mjs`
- `~/.agentmemory/launchd-wrapper.sh`

_Importance: 4 · Confidence: 1_
