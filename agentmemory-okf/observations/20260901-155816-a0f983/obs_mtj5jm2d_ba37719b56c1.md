---
type: CommandRun
title: Inspected ChatGPT conversation export JSON structure
description: Ran Python script in /tmp/chatgpt-export/User Online Activity/ to list file sizes and keys
resource: agentmemory://observation/obs_mtj5jm2d_ba37719b56c1
tags: ["ChatGPT export", "JSON conversation schema", "conversation mapping", "commandrun"]
timestamp: 2026-09-01T21:01:08.337214+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 4
confidence: 1
---
# Summary

A Python script inspected the ChatGPT conversation export files, confirming 406 total conversations across 4 JSON files with a consistent schema. Each conversation is a list item containing mapping, conversation_id, timestamps, model metadata, and moderation data. This establishes the data structure for processing the user's conversation history.

## Facts
- 4 conversation JSON files found: conversations-000.json, conversations-001.json, conversations-002.json, conversations-003.json
- conversations-000.json through 002.json each contain 100 conversations; conversations-003.json contains 6
- Total conversations: 406
- Conversation object keys include: conversation_id, title, create_time, update_time, mapping, current_node, default_model_slug, gizmo_type, is_archived, is_starred, voice, memory_scope, moderation_results, atlas_mode_enabled, context_scopes
- Command exit code was 0 with no errors

## Concepts
- ChatGPT export
- JSON conversation schema
- conversation mapping

## Files
- `/tmp/chatgpt-export/User Online Activity/conversations-000.json`
- `/tmp/chatgpt-export/User Online Activity/conversations-001.json`
- `/tmp/chatgpt-export/User Online Activity/conversations-002.json`
- `/tmp/chatgpt-export/User Online Activity/conversations-003.json`

_Importance: 4 · Confidence: 1_
