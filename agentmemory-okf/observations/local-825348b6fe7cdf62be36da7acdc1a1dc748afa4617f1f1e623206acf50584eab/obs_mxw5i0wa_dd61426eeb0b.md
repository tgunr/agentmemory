---
type: CommandRun
title: Read WireGate class in dispatch.py lines 118-205
description: sed -n '118,205p' src/freefall/server/dispatch.py in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw5i0wa_dd61426eeb0b
tags: ["Python class inheritance", "SafetyGate", "risk checking", "confirmation workflow", "held keys", "commandrun"]
timestamp: 2026-12-20T17:59:43.882705+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

The terminal command displayed lines 118-205 of src/freefall/server/dispatch.py, revealing the WireGate safety gate class. It handles risk checking, confirmation requests, and held-key state synchronization between the gate and client for mutating operations.

## Facts
- WireGate extends SafetyGate and takes session and decider in __init__
- live mode is session.mode != "dry-run"; risk_check="off" only applies to dry runs, mutating ops always risk-checked in background/drive mode
- reported_held() returns keys client says are down, normalized via normalize_key; unreadable reports count as every modifier held
- held_keys() and mouse_held() combine gate-held set with client-reported held keys
- ask() sends confirm.request with 60s timeout, summary includes held keys, returns approved is True
- finalize() calls self.ordered_verdict(cmd, v)

## Concepts
- Python class inheritance
- SafetyGate
- risk checking
- confirmation workflow
- held keys

## Files
- `src/freefall/server/dispatch.py`

_Importance: 5 · Confidence: 1_
