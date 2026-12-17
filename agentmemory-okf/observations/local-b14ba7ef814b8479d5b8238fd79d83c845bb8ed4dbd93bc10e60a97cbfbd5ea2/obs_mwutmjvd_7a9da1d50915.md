---
type: CommandRun
title: Terminal command timeout during environment inspection
description: Attempting to inspect launchd wrapper and agentmemory source locations
resource: agentmemory://observation/obs_mwutmjvd_7a9da1d50915
tags: ["launchd wrapper", "environment variables", "command timeout", "iii-engine", "commandrun"]
timestamp: 2026-11-24T14:59:51.193339+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

An attempt to diagnose the environment by inspecting the launchd wrapper and searching for source directories timed out. The shell script revealed the configuration paths and environment variables used by the agentmemory engine.

## Facts
- The command timed out after 180 seconds (exit code 124).
- The launchd-wrapper.sh uses iii-engine with iii-config.yaml located at /Users/davec/MCP_Local/agentmemory/iii-config.yaml.
- AGENTMEMORY_DATA_DIR is set to /Users/davec/data/agentmemory.
- The current worker PID is 84894.
- The wrapper aims to avoid double-worker races by running iii-engine directly instead of dist/cli.mjs.

## Concepts
- launchd wrapper
- environment variables
- command timeout
- iii-engine

## Files
- `~/.agentmemory/launchd-wrapper.sh`
- `~/.agentmemory/worker.pid`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 4 · Confidence: 1_
