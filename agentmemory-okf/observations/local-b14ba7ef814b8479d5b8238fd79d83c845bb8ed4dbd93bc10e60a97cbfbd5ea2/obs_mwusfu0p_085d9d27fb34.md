---
type: discovery
title: AgentMemory infrastructure skill viewed: upgrade, iii-engine fix, launchd restart
description: skill_view returned full procedure for agent-memory-infrastructure v1.0.0
resource: agentmemory://observation/obs_mwusfu0p_085d9d27fb34
tags: ["AgentMemory", "iii-engine", "launchd", "state::list_keys", "circuit breaker", "Kilo model IDs", "Node version management", "service restart procedure", "discovery"]
timestamp: 2026-11-24T14:26:38.137463+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 6
confidence: 1
---
# Summary

The agent viewed the agent-memory-infrastructure skill, which documents how to upgrade AgentMemory, repair iii-engine incompatibilities, and restart via launchd on macOS. The skill contains critical operational details including Node version PATH ordering, state::list_keys fallback registration, circuit breaker reset requirements, Kilo model ID formatting, and a multi-step clean-slate restart procedure involving launchctl, pid file cleanup, and pgrep verification.

## Facts
- Skill name: agent-memory-infrastructure, version 1.0.0, author Hermes Agent, license MIT, platform macos
- Tags: agentmemory, iii-engine, upgrade, launchd; related skill: service-debugging
- state::list_keys unregistered causes readiness probe to hang 120s and all routes to return 404; fix: register fallback handler in src/index.ts calling state::list and extracting each value's id field before waitForStateReady
- Node 26 vs Node 22: @iii-dev/helpers fails under Node 26; PATH must prepend .hermes/node/bin (Node 22) before /opt/homebrew/bin (Node 26) in both plist and wrapper script; launchd does not expand $HOME in plist PATH — use absolute paths
- iii-config.yaml is untracked — git checkout can remove it; recreate from known-good template before restarting
- compression/retry is POST-only and exists only in v0.9.32+
- AGENTMEMORY_LLM_PROVIDER=openai must be set in ~/.agentmemory/.env, otherwise OPENAI_API_KEY is set but AgentMemory never calls the LLM and every compression silently fails (parse_failed / compression_failed)
- Restart requires clean slate: launchctl unload, kill iii/worker processes, mv ~/.iii/run to backup, remove ~/.agentmemory/iii.pid / iii-engine.pid / agentmemory-service.pid, then launchctl load; confirm both iii and node dist/index.mjs running via pgrep; health:200 means worker finished booting
- ResilientProvider circuit breaker: opens after 3 failures within 60s, stays open 30s, throws circuit_breaker_open caught by compress.ts as compression_failed; restart service to reset breaker
- Local Ollama on port 11434 is single-threaded; large models (qwen3:14b, 8.5GB) block HTTP frontend; prefer qwen3:1.7b for compression volume
- Kilo model IDs do NOT carry kilo/ prefix — use kilo-auto/small, not kilo/kilo-auto/small; kilo-auto/balanced does not exist (404); kilo-auto/efficient exists but is BYOK-blocked
- Full 7-step upgrade procedure is in references/upgrade-procedure.md

## Concepts
- AgentMemory
- iii-engine
- launchd
- state::list_keys
- circuit breaker
- Kilo model IDs
- Node version management
- service restart procedure

## Files
- `references/upgrade-procedure.md`
- `src/index.ts`
- `~/.agentmemory/.env`
- `~/.iii/run`
- `~/.agentmemory/iii.pid`
- `dist/index.mjs`
- `iii-config.yaml`

_Importance: 6 · Confidence: 1_
