---
type: FileRead
title: Read Telegram Business Adapter
description: /warden/adapters/business.py
resource: agentmemory://observation/obs_mvw7wt9r_13881a7cec09
tags: ["Telegram Bot API", "aiogram", "Adapter pattern", "Telegram Business mode", "Secretary Mode", "fileread"]
timestamp: 2026-10-31T09:47:48.395529+00:00
source: agentmemory
session_id: local-2d6a645cd3f3483338ff9185e927b4eb987d941f4fee231ff762f8b22227cf04
importance: 5
confidence: 1
---
# Summary

The file defines the adapter for Telegram Business features, managing how the bot interacts with business-related updates. It includes logic for permission checking (can_reply, can_read_messages) and ensures compliance with Telegram's 24h reply window.

## Facts
- Implements Telegram Business support using Bot API >= 7.2.
- Requires "Secretary Mode" enabled via @BotFather.
- Handles business_connection, business_message, edited_business_message, and deleted_business_messages.
- Implements a 24h window for sending messages as the business owner.
- Uses aiogram for Telegram interaction; dependency is required for 'serve' mode.
- Mapping logic converts Telegram Messages to transport-agnostic Contact models.

## Concepts
- Telegram Bot API
- aiogram
- Adapter pattern
- Telegram Business mode
- Secretary Mode

## Files
- `/Users/davec/Desktop/telegram-warden/warden/adapters/business.py`

_Importance: 5 · Confidence: 1_
