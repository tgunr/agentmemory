---
type: conversation
title: AgentMemory Reorg Recovery Skill Viewed
description: skill_view output detailing 404 recovery and OKF indexing
resource: agentmemory://observation/obs_mxu52e7a_aa5bba36e582
tags: ["AgentMemory", "iii engine", "Node version compatibility", "launchd LaunchAgent", "state::list_keys readiness probe", "conversation"]
timestamp: 2026-12-19T08:12:02.278644+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 6
confidence: 1
---
# Summary

The agent viewed the agentmemory-reorg-recovery skill documentation, which explains how to recover from AgentMemory 404s after a reorg or upgrade. Critical details include requiring Node 22 (not Node 26), correcting PATH in both the launchd wrapper and plist, and avoiding v0.9.33+ because an unregistered state::list_keys handler causes a boot-time readiness probe failure that makes all routes return 404.

## Facts
- Skill: agentmemory-reorg-recovery — fixes AgentMemory 404s after reorg/upgrade or indexes OKF bundles to AM
- Topology: LaunchAgent com.github.agentmemory.plist → ~/.agentmemory/launchd-wrapper.sh → iii --config /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- iii engine ports: :3111 REST, :3112 streams, :49134 WS; iii-exec spawns node dist/index.mjs registering 260 api::* routes under /agentmemory/* and serving :3113 viewer
- Data store: /Users/davec/data/agentmemory/data/state_store.db; OKF mirror is AM→OKF only via okf_mirror.sh
- Node 22 required at /Users/davec/.hermes/node/bin/node v22.22.3; Node 26 crashes worker due to missing @iii-dev/helpers
- PATH fix: prepend $HOME/.hermes/node/bin in launchd-wrapper.sh; use literal /Users/davec/.hermes/node/bin in plist EnvironmentVariables PATH (launchd does not expand $HOME)
- v0.9.27 is last working version; v0.9.33+ incompatible because src/index.ts never registers state::* handlers, so state::list_keys readiness probe times out and every route returns 404

## Concepts
- AgentMemory
- iii engine
- Node version compatibility
- launchd LaunchAgent
- state::list_keys readiness probe

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/.agentmemory/launchd-wrapper.sh`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/Users/davec/data/agentmemory/data/state_store.db`

_Importance: 6 · Confidence: 1_
