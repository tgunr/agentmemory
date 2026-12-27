---
type: CommandRun
title: Quick commands audit across Hermes profiles
description: Checked all 9 profiles for quick_commands presence and keys
resource: agentmemory://observation/obs_mtf7i86b_8d6223b8d6a1
tags: ["Hermes profiles", "quick_commands configuration", "commandrun"]
timestamp: 2026-08-30T02:44:58.208762+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 2
confidence: 1
---
# Summary

A Python one-liner iterated through all Hermes profile config.yaml files to verify quick_commands presence and list their keys. Every profile has quick_commands; the key sets are mostly consistent with a shared baseline, with profile-specific additions for cc, default, develop, and ollama.

## Facts
- All 9 profiles (ai, cc, default, develop, ollama, personal, ranch, shop, systems) have quick_commands present
- Common keys across all profiles: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap, tq08, tq14, tq27, tq-stop
- cc profile adds skill-to-external, sync-external, sync-to-external, pu
- default profile adds reset, suspend-mini, resume-mini, topmem
- develop and ollama profiles add reset
- Command ran with exit code 0, no errors

## Concepts
- Hermes profiles
- quick_commands configuration

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 2 · Confidence: 1_
