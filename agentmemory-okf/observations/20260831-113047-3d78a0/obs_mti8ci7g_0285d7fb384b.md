---
type: FileRead
title: Read claude_to_okf.py adapter script
description: Claude.ai export to OKF v0.1 bundle converter
resource: agentmemory://observation/obs_mti8ci7g_0285d7fb384b
tags: ["OKF bundle adapter", "Claude export parser", "data migration", "markdown generation", "fileread"]
timestamp: 2026-09-01T05:31:49.416671+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The script adapts Claude.ai data exports into the OKF v0.1 bundle format, parsing conversation JSON, project docs, and metadata into per-conversation markdown files. It handles multiple content block types and truncates noisy tool results. The read was truncated mid-file during tool_note function.

## Facts
- Script at /Users/davec/.hermes/scripts/claude_to_okf.py converts Claude.ai data exports into OKF v0.1 markdown bundles
- Reads three export components: conversations.json, projects/*.json, and light_metadata-000/
- Conversations are a flat list of 285 conversations with account, chat_messages, created_at, name, summary, updated_at, uuid fields
- No project linkage field exists between conversations and projects in the export
- chat_messages contain attachments, content blocks (text, tool_use, tool_result, thinking, voice_note), files, parent_message_uuid, sender, text, updated_at, uuid
- text field is flattened message text present on all messages; content holds structured blocks
- Projects contain docs with real knowledge content imported separately
- Output writes one claude__<uuid>.md file per conversation into ~/data/consolidated-okf/bundle/ (idempotent, deterministic filenames)
- CLI usage: python3 claude_to_okf.py <export_dir> [--dry-run] [--limit N] [--out DIR]
- TOOL_RESULT_TRUNCATE constant set to 400 characters for tool_result payloads
- Helper functions include iso, parse_iso, yaml_quote, msg_text, and tool_note

## Concepts
- OKF bundle adapter
- Claude export parser
- data migration
- markdown generation

## Files
- `/Users/davec/.hermes/scripts/claude_to_okf.py`

_Importance: 5 · Confidence: 1_
