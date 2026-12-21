---
type: FileRead
title: Read launchd wrapper script for agentmemory dev build
description: 25-line bash LaunchAgent wrapper that execs iii-engine with the dev-repo config
resource: agentmemory://observation/obs_mxmsh3mb_4fe626704414
tags: ["launchd LaunchAgent", "shell wrapper script", "iii-engine", "double-worker race", "environment variables", "foreground exec", "agentmemory", "fileread"]
timestamp: 2026-12-14T04:45:10.163997+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 3
confidence: 1
---
# Summary

Read the launchd wrapper script that boots the agentmemory dev build by exec'ing the iii binary with the dev-repo iii-config.yaml, keeping the engine in the foreground so launchd restarts it on failure. The comments document the key architectural rationale: running the engine directly avoids a double-worker race that occurs when dist/cli.mjs is run alongside the engine-spawned node dist/index.mjs worker. The script also sets a safe working directory and the required environment variables (data dir, stale-index flag, Redis URL, PATH).

## Facts
- File is 25 lines / 1029 bytes; not truncated, not binary
- Runs iii-engine directly via exec instead of dist/cli.mjs, which avoids a double-worker race (dist/cli.mjs also imports ./index.js alongside the engine-spawned worker)
- The iii-exec worker inside iii-config.yaml spawns node dist/index.mjs, which registers the REST API and starts the viewer
- Uses set -euo pipefail
- Changes directory to /Users/davec (with || true for stale launchd cwd), then to /Users/davec/MCP_Local/agentmemory
- Exports AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379, HOME=/Users/davec, and a PATH including $HOME/.hermes/node/bin, /opt/homebrew/bin, /opt/homebrew/sbin, /usr/local/bin, /usr/bin, /bin
- III_BIN=/Users/davec/.local/bin/iii; III_CONFIG=/Users/davec/MCP_Local/agentmemory/iii-config.yaml
- Engine stays in the foreground via exec so launchd can restart it on failure

## Concepts
- launchd LaunchAgent
- shell wrapper script
- iii-engine
- double-worker race
- environment variables
- foreground exec
- agentmemory

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 3 · Confidence: 1_
