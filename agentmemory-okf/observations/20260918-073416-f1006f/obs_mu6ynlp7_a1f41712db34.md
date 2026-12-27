---
type: discovery
title: AgentMemory Reorg/Restart Recovery Skill Viewed
description: skill_view returned agentmemory-reorg-recovery v1.0.0 by davec
resource: agentmemory://observation/obs_mu6ynlp7_a1f41712db34
tags: ["AgentMemory", "iii engine", "function registry corruption", "better-sqlite3 ABI mismatch", "LaunchAgent recovery", "AM reorg recovery", "discovery"]
timestamp: 2026-09-18T12:54:45.401133+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

The agent viewed the agentmemory-reorg-recovery skill document, which details recovery from AgentMemory 404s after /Volumes/AI reorg, brew upgrade, or restart. It distinguishes Mode A (native-module ABI mismatch requiring npm rebuild) from Mode B (engine registry corruption requiring worker cleanup and registry removal) and provides exact shell commands for each.

## Facts
- Skill name: agentmemory-reorg-recovery; description: Fix AgentMemory 404s after reorg/upgrade or index OKF to AM
- Tags: agentmemory, iii, okf, reorg, troubleshooting, restart, kilo, hermes
- Topology: LaunchAgent com.github.agentmemory.plist -> launchd-wrapper.sh -> iii --config /Volumes/AI/agentmemory/iii-config.yaml; iii holds :3111 REST, :3112 streams, :49134 WS; viewer serves :3113
- Data path: /Users/davec/data/agentmemory/data/state_store.db; OKF mirror is AM→OKF only via okf_mirror.sh
- Probe: curl -H "Authorization: Bearer $SECRET" http://127.0.0.1:3111/agentmemory/health; 401 = backend healthy, 404 = poisoned function registry (§11.9)
- Mode A = better-sqlite3 ABI mismatch (worker absent); fix with npm install then Mode B restart
- Mode B = registry corruption from launchctl unload/load racing old worker; fix: unload, pkill iii/dist/index.mjs, rm -rf ~/.iii/workers, remove pid files, launchctl load, wait 18s
- SECRET sourced from ~/.agentmemory/.env via AGENTMEMORY_SECRET

## Concepts
- AgentMemory
- iii engine
- function registry corruption
- better-sqlite3 ABI mismatch
- LaunchAgent recovery
- AM reorg recovery

## Files
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/.agentmemory/.env`
- `/Users/davec/data/agentmemory/data/state_store.db`
- `~/.iii/workers`

_Importance: 6 · Confidence: 1_
