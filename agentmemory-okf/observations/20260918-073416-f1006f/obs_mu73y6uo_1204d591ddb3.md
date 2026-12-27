---
type: Observation
title: Viewed AgentMemory reorg recovery skill (404 troubleshooting)
description: skill_view: productivity/agentmemory-reorg-recovery
resource: agentmemory://observation/obs_mu73y6uo_1204d591ddb3
tags: ["AgentMemory 404 recovery", "iii engine function registry corruption", "better-sqlite3 ABI mismatch", "LaunchAgent reload race condition", "OKF to AM one-way mirror", "observation"]
timestamp: 2026-09-18T15:22:57.450322+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

The agent viewed the agentmemory-reorg-recovery skill, which documents recovery from AgentMemory 404s after a /Volumes/AI reorg, brew upgrade, or restart. It provides topology details, a health probe to distinguish backend health (401) from registry poisoning (404), and two repair modes: Mode A for better-sqlite3 ABI mismatch and Mode B for engine registry corruption requiring process cleanup and LaunchAgent reload in Terminal.app.

## Facts
- Skill name: agentmemory-reorg-recovery; fixes AgentMemory 404s after reorg/upgrade or indexes OKF to AM
- Tags: agentmemory, iii, okf, reorg, troubleshooting, restart, kilo, hermes
- Topology: LaunchAgent com.github.agentmemory.plist → ~/.agentmemory/launchd-wrapper.sh → iii --config /Volumes/AI/agentmemory/iii-config.yaml
- iii ports: :3111 REST, :3112 streams, :49134 WS; iii-exec node dist/index.mjs registers 260 api::* routes under /agentmemory/* serving viewer on :3113
- Data store: /Users/davec/data/agentmemory/data/state_store.db; OKF mirror is AM→OKF only via okf_mirror.sh, no automatic OKF→AM path
- Probe: curl http://127.0.0.1:3111/agentmemory/health with Bearer AGENTMEMORY_SECRET; 401=backend healthy, 404=engine function-registry poisoned (§11.9)
- Mode A: better-sqlite3 ABI mismatch (NODE_MODULE_VERSION 127 requires 147), fix via npm install then Mode B restart
- Mode B: registry corruption from unload+load race while old worker alive; must rm -rf ~/.iii/workers, pkill iii/dist/index.mjs, wait for exit, then launchctl load
- Mode B restart block must run in Terminal.app because the chat harness blocks pkill/rm/launchctl

## Concepts
- AgentMemory 404 recovery
- iii engine function registry corruption
- better-sqlite3 ABI mismatch
- LaunchAgent reload race condition
- OKF to AM one-way mirror

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/.agentmemory/launchd-wrapper.sh`
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `/Users/davec/data/agentmemory/data/state_store.db`
- `~/.iii/workers`
- `~/.agentmemory/.env`
- `/tmp/agentmemory.stdout.log`

_Importance: 5 · Confidence: 1_
