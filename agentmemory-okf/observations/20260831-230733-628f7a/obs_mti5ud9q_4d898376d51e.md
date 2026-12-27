---
type: FileRead
title: Read grok_to_okf.py adapter script
description: Grok data-export to OKF v0.1 bundle converter
resource: agentmemory://observation/obs_mti5ud9q_4d898376d51e
tags: ["Grok export adapter", "OKF bundle", "Mongo extended JSON", "conversation thread reconstruction", "fileread"]
timestamp: 2026-09-01T04:21:43.975503+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

Read the full Grok-to-OKF adapter script. It locates prod-grok-backend.json in a zip or directory, parses Mongo-extended-JSON timestamps, reconstructs linear conversation threads from leaf_response_id path chains, and emits deterministic OKF markdown files per conversation.

## Facts
- Script at /Users/davec/.hermes/scripts/grok_to_okk.py converts Grok exports (zip or extracted dir) to OKF markdown files
- Writes one OKF markdown per conversation into ~/data/consolidated-okf/bundle/ with prefix grok__
- Input must contain prod-grok-backend.json with conversations, projects, tasks, media_posts
- conversations[i] = {conversation: meta, responses: [{response, share_link}]}
- response fields: _id, conversation_id, message, sender (human|assistant|ASSISTANT), create_time (Mongo extended JSON), parent_response_id, model, children, path
- Linear thread derived from leaf_response_id's path list plus leaf itself
- Conversation.create_time is ISO; response create_time is Mongo extended JSON
- Idempotent via deterministic filenames grok__<conversation-id>.md
- CLI: python3 grok_to_okf.py <export.zip|extracted_dir> [--dry-run] [--limit N] [--out DIR]

## Concepts
- Grok export adapter
- OKF bundle
- Mongo extended JSON
- conversation thread reconstruction

## Files
- `/Users/davec/.hermes/scripts/grok_to_okf.py`

_Importance: 5 · Confidence: 1_
