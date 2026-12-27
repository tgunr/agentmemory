---
type: discovery
title: Loaded agent-memory-infrastructure skill
description: Skill for upgrading AgentMemory, repairing iii-engine, restarting via launchd on macOS
resource: agentmemory://observation/obs_mwureb1d_7f144321e7bb
tags: ["AgentMemory upgrade", "iii-engine", "launchd", "Node version mismatch", "state::list_keys fallback", "compression retry", "discovery"]
timestamp: 2026-11-24T13:57:27.265701+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

Loaded the agent-memory-infrastructure skill, which documents the procedure and pitfalls for upgrading AgentMemory, repairing iii-engine incompatibilities, and restarting via launchd on macOS. It covers Node version mismatches, launchd PATH handling, untracked config files, LLM provider env settings, and a clean-slate restart sequence.

## Facts
- Skill name: agent-memory-infrastructure, version 1.0.0, author Hermes Agent, license MIT, platform macOS
- Use cases: upgrading AgentMemory to a new tag; routes returning 404 or worker crashes with state::list_keys not found; iii spawning workers with wrong Node version
- Pitfall: state::list_keys unregistered causes readiness probe hang 120s and all routes 404; register fallback handler in src/index.ts calling state::list and extracting each value's id before waitForStateReady
- Pitfall: Node 26 vs Node 22 — @iii-dev/helpers fails under Node 26; PATH must prepend .hermes/node/bin (Node 22) before /opt/homebrew/bin (Node 26) in plist and wrapper script
- Pitfall: launchd does not expand $HOME in plist PATH — use absolute paths
- Pitfall: iii-config.yaml is untracked — git checkout can remove it; recreate from known-good template before restarting
- Pitfall: compression/retry is POST-only, exists only in v0.9.32+
- Pitfall: AGENTMEMORY_LLM_PROVIDER=openai missing → OPENAI_API_KEY set but AgentMemory never calls LLM; every compression silently fails (parse_failed/compression_failed); set in ~/.agentmemory/.env before restart
- Restart requires clean slate: launchctl unload, kill remaining iii/worker processes, mv ~/.iii/run ~/.iii/run.bak-<ts>, remove ~/.agentmemory/iii.pid/iii-engine.pid/agentmemory-service.pid, then launchctl load; confirm both iii and node dist/index.mjs running via pgrep before testing endpoints; health:200 means worker finished booting
- Support files: references/upgrade-procedure.md (7-step), references/iii-config-template.md, references/compression-recovery.md, references/env-config.md
- Skill directory: /Users/davec/.hermes/skills/agent-memory-infrastructure; related skill: service-debugging

## Concepts
- AgentMemory upgrade
- iii-engine
- launchd
- Node version mismatch
- state::list_keys fallback
- compression retry

## Files
- `/Users/davec/.hermes/skills/agent-memory-infrastructure/SKILL.md`

_Importance: 5 · Confidence: 1_
