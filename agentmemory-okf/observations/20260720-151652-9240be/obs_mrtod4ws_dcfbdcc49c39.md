---
type: discovery
title: AgentMemory debugging skill: dead durable:subscriber anti-pattern
description: Loaded skill documentation for debugging the agentmemory codebase (iii-engine + TypeScript)
resource: agentmemory://observation/obs_mrtod4ws_dcfbdcc49c39
tags: ["iii-engine Workers/Functions/Triggers", "durable:subscriber anti-pattern", "trigger wiring gaps", "hook to REST to function tracing", "Hermes session DB", "session lifecycle debugging", "TypeScript ESM tsdown", "KV scopes in SQLite", "discovery"]
timestamp: 2026-07-20T20:26:15.959889+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 7
confidence: 1
---
# Summary

The agentmemory-debugging skill was loaded, providing a debugging playbook for the iii-engine-based agentmemory codebase. Its core warning is that a feature can appear implemented yet never fire due to a wiring gap — typically a durable:subscriber with no publisher, as with the dead event::session::started subscription. It also warns about id/key mismatches breaking Hermes DB lookups and documents the full session-start trace path.

## Facts
- Skill name: agentmemory-debugging — describes debugging features in the agentmemory codebase (iii-engine + TypeScript), covering the dead durable:subscriber anti-pattern, tracing hook→REST→function→trigger chains, the Hermes session DB, and ad-hoc verification.
- AgentMemory architecture: iii-engine Workers/Functions/Triggers over WebSocket, file-based SQLite, TypeScript→ESM via tsdown; all routing goes through registerFunction/registerTrigger/sdk.trigger().
- Functions are registered with prefixes "mem::x", "api::x", "event::x" in src/functions/* and src/triggers/*; triggers: type "http" (REST endpoint, e.g. POST /agentmemory/..., the LIVE path for external callers via hooks/MCP), type "durable:subscriber" with config.topic (fires only when something triggers/publishes that topic), type "state" (reacts to KV scope changes).
- Hooks are standalone Node scripts in src/hooks/*.ts, bundled to plugin/scripts/*.mjs, that read JSON from stdin, POST to REST, and exit; state lives in src/state/schema.ts (KV scopes), src/state/kv.ts, src/state/hermes-sessions.ts (cross-refs the Hermes DB).
- Pitfall #1: a fully implemented function with a trigger can still never run if it subscribes to a topic nothing publishes — example: event::session::started subscribed to "agentmemory.session.started" but no code published it, so its Hermes-title lookup never executed; the real session-creation path was REST api::session::start with no such lookup.
- Detection for dead subscriber: search for config.topic, grep the repo (and plugin/, src/hooks/) for the exact topic to confirm a publisher in an sdk.trigger/publish call; only subscriber references mean it is dead; find the LIVE producer (REST api::* handler, e.g. POST /agentmemory/session/start → api::session::start in src/triggers/api.ts, called from src/hooks/session-start.ts).
- Fix: move the logic into the live producer's api::* handler, or make the producer actually publish the topic — never assume a registered subscriber is live.
- Pitfall #2: id/key mismatch breaks cross-DB lookups — synthetic ids like ses_<timestamp> never match a Hermes sessions.id; match on BOTH id and session_key (caller's opaque id) and forward the real client id and title from the hook payload.
- Session lifecycle tracing template: Hook stdin JSON (session_id, cwd, title?) → src/hooks/session-start.ts → POST /agentmemory/session/start → api::session::start (src/triggers/api.ts) → kv.set(KV.sessions, ...).

## Concepts
- iii-engine Workers/Functions/Triggers
- durable:subscriber anti-pattern
- trigger wiring gaps
- hook to REST to function tracing
- Hermes session DB
- session lifecycle debugging
- TypeScript ESM tsdown
- KV scopes in SQLite

## Files
- `src/hooks/session-start.ts`
- `src/triggers/api.ts`
- `src/state/schema.ts`
- `src/state/kv.ts`
- `src/state/hermes-sessions.ts`
- `references/hermes-session-db.md`
- `plugin/scripts/*.mjs`

_Importance: 7 · Confidence: 1_
