---
type: discovery
title: conversation-archive skill details retrieved
description: skill_view returned full spec for the conversation-archive skill
resource: agentmemory://observation/obs_mt4o317y_6a495a62db0f
tags: ["OKF markdown archive", "conversation export pipeline", "read-only mirror", "hermes state.db", "kilocode tasks ui_messages.json", "discovery"]
timestamp: 2026-08-22T17:43:34.888094+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full specification for the conversation-archive skill, which converts agent conversation history into read-only OKF markdown bundles. The skill supports Hermes (via state.db) and Kilo Code (via tasks/*/ui_messages.json) exports, consolidation into a unified bundle with master index.md, and includes documented pitfalls from a proven build on davec's machine.

## Facts
- Skill name: conversation-archive, version 1.0.0, author: hermes-curator
- Description: Archive chats into a read-only OKF markdown bundle
- Tags: archive, export, conversations, okf, hermes, kilocode, roo, cline, state.db
- Architecture: per-tool exporter → consolidator → optional mirror/cron mirror
- Scripts in ~/.hermes/scripts/: hermes_conversation_export.py, kilocode_conversation_export.py, consolidate_conversations.py
- Proven pipeline produced 749 docs (480 Hermes + 268 Kilo) in one bundle dir
- OKF v0.1 frontmatter: type, title, resource, tags, timestamp, session_id, source, input_tokens, output_tokens
- Pitfalls: never rm -rf bundle dir, tool-result leak grep is false positive, Kilo dir is kilocode.kilo-code, slugify_uid regex [^A-Za-z0-9._-]

## Concepts
- OKF markdown archive
- conversation export pipeline
- read-only mirror
- hermes state.db
- kilocode tasks ui_messages.json

## Files
- `~/.hermes/scripts/hermes_conversation_export.py`
- `~/.hermes/scripts/kilocode_conversation_export.py`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
