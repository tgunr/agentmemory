---
type: file_write
title: Created claude_to_okf.py adapter script
description: Converts Claude.ai export zips into OKF markdown bundle
resource: agentmemory://observation/obs_mti5wx7u_080e177e4d84
tags: ["OKF bundle adapter", "Claude export migration", "data export conversion", "file_write"]
timestamp: 2026-09-01T04:23:43.141841+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 6
confidence: 1
---
# Summary

A new adapter script was created to transform Claude.ai data exports into the OKF v0.1 markdown bundle format. It parses the flat conversation list, extracts message text and tool activity notes, and writes deterministic per-conversation markdown files. The script is idempotent and supports dry-run and limit flags.

## Facts
- Written to /Users/davec/.hermes/scripts/claude_to_okf.py (12308 bytes)
- Reads conversations.json (flat list of 285 conversations), projects/*.json, light_metadata-000/
- Writes one OKF markdown file per conversation into ~/data/consolidated-okf/bundle/ with prefix claude__
- Idempotent: deterministic filenames claude__<uuid>.md
- Usage: python3 claude_to_okf.py <export_dir> [--dry-run] [--limit N] [--out DIR]
- Handles chat_messages with text, content blocks (text/tool_use/tool_result/thinking/voice_note), files, attachments
- Projects docs imported separately as real knowledge
- Lint passed, file verified

## Concepts
- OKF bundle adapter
- Claude export migration
- data export conversion

## Files
- `/Users/davec/.hermes/scripts/claude_to_okf.py`

_Importance: 6 · Confidence: 1_
