---
type: discovery
title: hermes-conversation-export skill overview
description: Export Hermes/Kilo conversations into OKF v0.1 markdown bundles
resource: agentmemory://observation/obs_mti6bnbs_73e6a6de36a1
tags: ["OKF v0.1 markdown bundle", "conversation export", "Kilo Code task export", "state.db consolidation", "discovery"]
timestamp: 2026-09-01T04:35:10.164514+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-conversation-export skill documenting how to export Hermes and Kilo Code conversations into OKF v0.1 markdown bundles. Covers script usage, output layout, Kilo event-to-OKF mapping, known pitfalls, and frontmatter schema.

## Facts
- Skill exports sessions from ~/.hermes/state.db and Kilo Code tasks into plain-text OKF v0.1 markdown bundles
- Scripts: hermes_conversation_export.py, kilocode_conversation_export.py, consolidate_conversations.py, hermes-okf-mirror.sh under ~/.hermes/scripts/
- Output dirs: ~/data/hermes-okf/bundle/, ~/data/kilo-okf/bundle/, ~/data/consolidated-okf/bundle/ (merged with hermes__/kilo__ prefixes + index.md)
- OKF frontmatter includes type, title, resource, tags, timestamp, session_id, source, input_tokens, output_tokens
- Pitfalls fixed: slugify_uid must use [^A-Za-z0-9._-]; Kilo ask=command stores command in text as plain string not JSON
- Design: one doc per session; source tags hermes/kilo; consolidated read-only merge

## Concepts
- OKF v0.1 markdown bundle
- conversation export
- Kilo Code task export
- state.db consolidation

## Files
- `~/.hermes/scripts/hermes_conversation_export.py`
- `~/.hermes/scripts/kilocode_conversation_export.py`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 5 · Confidence: 1_
