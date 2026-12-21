---
type: Error
title: Memory replace failed: 4,215/4,096 char limit exceeded
description: Attempted to consolidate the Mac mini ↔ pro.local topology entry in memory
resource: agentmemory://observation/obs_mt7edo9a_dc2b7d34c909
tags: ["Hermes 2-Mac topology", "computer_use installation target host", "TCC / APFS volume write restrictions", "memory store character limit", "agent runtime vs GUI host", "error"]
timestamp: 2026-08-24T15:35:13.673133+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 6
confidence: 1
---
# Summary

The agent tried to consolidate a memory entry so it records the correct two-Mac split (GUI on pro.local, agent runtime on mini.local) and emphasizes that computer-use installs must be executed on mini. The replace was rejected because the memory store would end up at 4,215 of 4,096 characters, so the edit must be retried with additional entries shortened or removed in the same batch. The underlying topology fact is important because running computer_use installs on pro.local appears to succeed but silently does nothing for the agent runtime.

## Facts
- Action: memory "replace" on target memory; old_text was the mini="32 GB unified RAM, zsh+conda(base)" entry noting /Volumes/* TCC write blocks from SSH and scripted Terminal.app.
- New text clarified: Hermes 2-Mac topology — GUI/viewer = pro.local; AGENT RUNTIME (models, ~/.hermes, cua-driver/computer_use, MCP servers) = mini.local (32GB, zsh+conda base).
- `hermes computer-use install` and computer_use dependency fixes MUST run on MINI; running them on pro "succeeds" but is a no-op for the agent.
- LOCAL APFS /Volumes/AI and /Volumes/work are NOT writable from SSH or scripted Terminal.app — only from an INTERACTIVE tab the user types into.
- Failure: after applying all 1 operations memory would be at 4,215/4,096 chars — over the limit; entries must be shortened or removed in the same batch before retrying.
- Existing entries occupy most of the budget (topology, behavioral parked-ack, token/cost optimization, secrets handling, MCP Router retirement, Hermes 65K context requirement, MLX-only providers, auth workflow, debug-process feedback, tg-main update workflow, BlueBubbles removal, LLM benchmarking prefs).

## Concepts
- Hermes 2-Mac topology
- computer_use installation target host
- TCC / APFS volume write restrictions
- memory store character limit
- agent runtime vs GUI host

## Files
- `~/.hermes`

_Importance: 6 · Confidence: 1_
