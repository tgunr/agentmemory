---
type: FileRead
title: Viewed agent-memory-infrastructure skill
description: Skill for upgrading AgentMemory, fixing iii-engine, restarting via launchd on macOS
resource: agentmemory://observation/obs_mwuscgm8_2a3018b34505
tags: ["AgentMemory upgrade", "iii-engine", "launchd service management", "state::list_keys fallback", "Node version PATH", "Kilo compression gateway", "fileread"]
timestamp: 2026-11-24T14:24:00.800086+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

Retrieved the agent-memory-infrastructure skill describing upgrade and recovery procedures for AgentMemory on macOS. It documents common failure modes including state::list_keys registration, Node version PATH ordering, launchd environment handling, and LLM compression configuration pitfalls.

## Facts
- Skill version 1.0.0 by Hermes Agent, platform macos, tags agentmemory/iii-engine/upgrade/launchd
- Related skill: service-debugging
- Full 7-step upgrade procedure is in references/upgrade-procedure.md
- Pitfall: register fallback state::list_keys handler in src/index.ts before waitForStateReady
- Pitfall: PATH must prepend .hermes/node/bin (Node 22) before /opt/homebrew/bin (Node 26) in plist and wrapper
- Pitfall: launchd does not expand $HOME in plist PATH; use absolute paths
- Pitfall: iii-config.yaml is untracked and may be removed by git checkout; recreate from template
- Pitfall: compression/retry is POST-only and exists only in v0.9.32+
- Pitfall: AGENTMEMORY_LLM_PROVIDER=openai must be set in ~/.agentmemory/.env or compression silently fails
- Pitfall: clean-slate restart: unload launchd, kill iii/worker, move ~/.iii/run, remove pid files, reload
- Pitfall: Kilo model IDs have no kilo/ prefix; use kilo-auto/efficient; invalid IDs trip circuit breaker
- Pitfall: rewrite ~/.agentmemory/.env with python3 dict merge to avoid stale duplicate lines

## Concepts
- AgentMemory upgrade
- iii-engine
- launchd service management
- state::list_keys fallback
- Node version PATH
- Kilo compression gateway

## Files
- `references/upgrade-procedure.md`
- `references/iii-config-template.md`
- `references/compression-recovery.md`
- `references/env-config.md`

_Importance: 4 · Confidence: 1_
