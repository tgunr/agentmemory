---
type: CommandRun
title: Checked Hermes curator usage for agentmemory and affinity
description: Filtered curator listing for agentmemory and affinity entries.
resource: agentmemory://observation/obs_mu73mc2x_fede12d5ddd0
tags: ["Hermes curator", "agentmemory integration", "CLI usage filtering", "commandrun"]
timestamp: 2026-09-18T15:13:44.354887+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

The terminal command queried Hermes curator usage and filtered results for agentmemory and affinity. It returned five entries, showing active recent integrations such as agentmemory-hermes-integration and older entries like affinity-workflows from 72d ago.

## Facts
- Ran `hermes curator usage 2>&1 | grep -i "agentmemory\|affinity" | head -10` with a 30-second timeout.
- Command exited with code 0.
- Output listed 5 agent/affinity-related curator entries.
- agentmemory-hermes-integration: type agent; values 85, 85, 88, 258; last used 2h ago.
- kilo-agentmemory-integration: type agent; values 41, 4, 4, 49; last used 6h ago.
- okf-agentmemory-index: type agent; values 14, 14, 12, 40; last used 1h ago.
- affinity-workflows: type agent; values 4, 4, 6, 14; last used 72d ago.
- agentmemory-reorg-recovery: type agent; values 2, 2, 0, 4; last used 2h ago.

## Concepts
- Hermes curator
- agentmemory integration
- CLI usage filtering

_Importance: 2 · Confidence: 1_
