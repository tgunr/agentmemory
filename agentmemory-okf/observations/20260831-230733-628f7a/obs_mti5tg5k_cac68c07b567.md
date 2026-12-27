---
type: discovery
title: Inspected conversations.json export structure
description: 31MB Claude conversation export with 285 conversations
resource: agentmemory://observation/obs_mti5tg5k_cac68c07b567
tags: ["Claude conversation export schema", "JSON data inspection", "chat_messages structure", "discovery"]
timestamp: 2026-09-01T04:21:01.061303+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 4
confidence: 1
---
# Summary

Inspected the Claude conversation export to understand its schema before processing. The file contains 285 conversations; each has chat_messages with structured content blocks including citations, timestamps, and text. This establishes the parsing contract for any downstream import or analysis tool.

## Facts
- File: /Users/davec/Downloads/conversations.json, size 31,247,405 bytes
- Top-level is a list of 285 conversations
- Conversation keys: account, chat_messages, created_at, name, summary, updated_at, uuid
- Messages stored under 'chat_messages' field, each with keys: attachments, content, created_at, files, parent_message_uuid, sender, text, updated_at, uuid
- Message content is a list of dicts with keys: citations, flags, start_timestamp, stop_timestamp, text, type
- Sample conversation: "Mastering SwiftUI Coding", uuid a542ab30-5dc2-4de4-b787-e6de511b77d4, created 2024-05-07

## Concepts
- Claude conversation export schema
- JSON data inspection
- chat_messages structure

## Files
- `/Users/davec/Downloads/conversations.json`

_Importance: 4 · Confidence: 1_
