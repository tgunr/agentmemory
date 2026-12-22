---
type: discovery
title: Viewed telegram-bots skill metadata
description: skill_view tool returned skill definition and usage guide
resource: agentmemory://observation/obs_mx8yzwzh_2d078b9857e9
tags: ["Telegram bots", "aiogram", "Telegram Business mode / Secretary Mode", "business_connection_id", "dry_run safety pattern", "discovery"]
timestamp: 2026-12-04T12:38:59.261681+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

The agent viewed the telegram-bots skill card, which documents how to wire Telegram bots with Business/Secretary Mode auto-replies. It covers setup on the Telegram side, handler wiring rules for four business update types, reply routing via business_connection_id, and safety discipline including dry_run defaults. This matters because it establishes the canonical pattern for building bots that reply as the account owner.

## Facts
- Tool: skill_view with input name=telegram-bots; status ok, duration 190ms
- Skill: telegram-bots v1.0.0, author Hermes, license MIT; description: Wire and debug Telegram bots; Business mode auto-replies
- Tags: telegram, aiogram, bots, business-mode, automation; related skills: integrations/api-access, hermes-cron
- Business mode requires Telegram Bot API ≥ 7.2 and business_connection_id; Secretary Mode enabled via @BotFather Bot Settings, not a Premium feature
- Four update types must be handled: business_connection, business_message, edited_business_message, deleted_business_messages; default allowed_updates omits them
- Safety: default dry_run=True enforced inside adapter; re-check stored connection rights before every send; skip messages with sender_business_bot set or from_user.id == connection.user.id
- Reply trick: send_message(chat_id=msg.chat.id, text=..., business_connection_id=msg.business_connection_id) sends as the human, not the bot
- Reference document: references/business-mode.md covers depth fields, rights, schema, 24h window

## Concepts
- Telegram bots
- aiogram
- Telegram Business mode / Secretary Mode
- business_connection_id
- dry_run safety pattern

## Files
- `references/business-mode.md`

_Importance: 4 · Confidence: 1_
