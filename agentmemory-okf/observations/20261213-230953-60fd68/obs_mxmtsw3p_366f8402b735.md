---
type: discovery
title: Hermes Profile Usage Summary
description: Analyzing session distribution across Hermes profiles via SQLite
resource: agentmemory://observation/obs_mxmtsw3p_366f8402b735
tags: ["sqlite3", "profile management", "session analytics", "model usage patterns", "discovery"]
timestamp: 2026-12-14T05:22:19.909350+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The user executed a shell script to aggregate and summarize session usage across multiple Hermes profiles. This reveals the distribution of models and interaction sources (cron, tui, desktop, etc.) for each profile configuration.

## Facts
- Total profiles identified: default, ai, cc, designer, ollama, systems, worker
- The 'default' profile has the highest session count (1114), primarily using 'kilo-auto/free' via cron.
- The 'ollama' profile (136 sessions) frequently uses local models like qwen3-14b-tq4.
- The 'ai' and 'cc' profiles show significant usage of 'tencent/hy3:free' and 'kilo-auto/efficient'.
- Data was extracted by querying state.db files in $HOME/.hermes and $HOME/.hermes/profiles/ using sqlite3.

## Concepts
- sqlite3
- profile management
- session analytics
- model usage patterns

## Files
- `$HOME/.hermes/state.db`
- `$HOME/.hermes/profiles/*/state.db`

_Importance: 3 · Confidence: 1_
