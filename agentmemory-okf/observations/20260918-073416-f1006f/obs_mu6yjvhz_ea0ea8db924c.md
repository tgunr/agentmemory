---
type: discovery
title: Hermes conversation export skill viewed
description: skill_view for hermes-conversation-export
resource: agentmemory://observation/obs_mu6yjvhz_ea0ea8db924c
tags: ["OKF v0.1 markdown bundle", "Hermes conversation export", "state.db", "kilocode conversation export", "consolidated OKF bundle", "discovery"]
timestamp: 2026-09-18T12:51:51.473235+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-conversation-export skill definition, which documents exporting Hermes and Kilo Code conversations into compressible OKF v0.1 markdown bundles. The system uses Python scripts to read SQLite state.db and JSON task files, then consolidates both sources into a unified searchable archive with a master index.

## Facts
- Skill name: hermes-conversation-export
- Exports Hermes session conversations from ~/.hermes/state.db into OKF v0.1 markdown bundles
- Key script: ~/.hermes/scripts/hermes_conversation_export.py reads state.db → writes one .md per session
- Kilo Code export script: ~/.hermes/scripts/kilocode_conversation_export.py reads tasks/*/ui_messages.json → OKF .md per task
- Consolidation script: ~/.hermes/scripts/consolidate_conversations.py merges both bundles into ~/data/consolidated-okf/bundle/ with index.md
- Nightly wrapper: ~/.hermes/scripts/hermes-okf-mirror.sh exports, logs, creates dated .tar.gz archive
- OKF frontmatter includes type, title, resource, tags, timestamp, session_id, source, input_tokens, output_tokens
- Output layout: ~/data/hermes-okf/bundle/, ~/data/kilo-okf/bundle/, ~/data/consolidated-okf/bundle/
- Pitfall fixed: slugify_uid regex [^A-Za-z0-9._-] prevents UUID collapse into one file
- Kilo ask=command events store command in text as plain string, not JSON

## Concepts
- OKF v0.1 markdown bundle
- Hermes conversation export
- state.db
- kilocode conversation export
- consolidated OKF bundle

## Files
- `~/.hermes/scripts/hermes_conversation_export.py`
- `~/.hermes/scripts/kilocode_conversation_export.py`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/hermes-okf-mirror.sh`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
