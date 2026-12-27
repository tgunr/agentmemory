---
type: CommandRun
title: Extracted ChatLLM FAQ text about importing ChatGPT/Claude conversations
description: Parsed /tmp/faq.html for keywords: import, export, download, ChatGPT, Claude, history
resource: agentmemory://observation/obs_mti7urg3_14e2e52e52e4
tags: ["conversation import", "ChatGPT data export", "Claude data export", "ChatLLM", "commandrun"]
timestamp: 2026-09-01T05:18:01.582362+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

A terminal command parsed /tmp/faq.html and extracted FAQ text around import/export/download keywords. The content documents ChatLLM's conversation import feature from ChatGPT and Claude, including export paths, upload limits (ZIP/JSON up to 500MB), image support, and paid-plan availability.

## Facts
- ChatLLM imports full chat history from ChatGPT and Claude, preserving original conversation dates
- ChatGPT export path: Settings → Data Controls → Export Data, then email download link
- Claude export path: Settings → Privacy → Export Data, then email download link
- Import steps: profile picture → Profile page → expand "Import Conversations" → select source → upload export file (ZIP or JSON, up to 500MB) → click Import
- Images in chats are included in the export and carried over during import
- Imported conversations appear in chat list as added; email summary sent when import finishes
- Conversation import is available only on paid plans

## Concepts
- conversation import
- ChatGPT data export
- Claude data export
- ChatLLM

## Files
- `/tmp/faq.html`

_Importance: 3 · Confidence: 1_
