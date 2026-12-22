---
type: CommandRun
title: Hermes agentmemory_observer config inspection across profiles
description: post_tool_call terminal check of observer state in ~/.hermes
resource: agentmemory://observation/obs_muuru4mc_4e41ed62a4ba
tags: ["agentmemory_observer", "Hermes profiles", "state.db", "commandrun"]
timestamp: 2026-10-05T04:50:20.769707+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic terminal command to check whether agentmemory_observer is disabled in the designer and cc Hermes profiles, inspect enabled blocks, diff the ai vs default plugin copies, and verify worker config and state.db sizes. Confirmed the observer is disabled in designer and cc, identified the fallback state.db resolution logic in the default plugin copy, and confirmed worker and designer state.db files are present and non-empty.

## Facts
- agentmemory_observer appears in disabled-list for both designer and cc profiles (grep count 1 each)
- designer config.yaml has enabled: true blocks at lines 64 and 267 (model and snapshot pruning settings)
- diff between ai and default agentmemory_observer/__init__.py shows: hardcoded /Users/davec/.agentmemory/.env vs Path.home(), added quote stripping, added PROJECT_PATH, and _PLUGIN_STATE_DB / _resolve_hermes_state_db fallback preferring non-empty profile state.db over ~/.hermes/state.db
- profiles/worker/config.yaml exists: 4620 bytes, 190 lines
- profiles/designer/state.db is 7,065,600 bytes; profiles/worker/state.db is 7,405,568 bytes; both non-empty

## Concepts
- agentmemory_observer
- Hermes profiles
- state.db

## Files
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/ai/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/profiles/default/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/profiles/designer/state.db`
- `~/.hermes/profiles/worker/state.db`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
