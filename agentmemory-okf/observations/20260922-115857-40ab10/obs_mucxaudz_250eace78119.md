---
type: FileRead
title: Read profile_routing.py for gateway profile routing logic
description: Read file /Users/davec/.hermes/hermes-agent/gateway/profile_routing.py
resource: agentmemory://observation/obs_mucxaudz_250eace78119
tags: ["profile-based routing", "conjunctive matching", "specificity scoring", "WhatsApp identity alias expansion", "adapter profile scoping", "fileread"]
timestamp: 2026-09-22T17:03:27.572815+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 2
confidence: 1
---
# Summary

Read the profile_routing.py module which implements conjunctive, specificity-scored routing that maps Discord/Telegram/WhatsApp senders and locations to gateway profiles. The module defines ProfileRoute dataclass with specificity weighting, WhatsApp identity alias expansion via expand_whatsapp_aliases, and adapter_profile scoping to prevent cross-profile re-homing of Telegram DMs.

## Facts
- File implements profile-based routing matching senders/locations to profiles with conjunctive matching and additive specificity scoring
- Specificity formula: 2*guild_id + 4*chat_id + 8*thread_id + 16*user_id, default profile fallback
- WhatsApp identity matching uses expand_whatsapp_aliases to collapse bare numbers, JIDs, and LIDs into one identity; non-user suffixes (@g.us, @broadcast, @newsletter) are excluded
- ProfileRoute dataclass fields: name, platform, profile, guild_id, chat_id, thread_id, enabled, bot_profile, user_id
- Route matches require adapter_profile to match the owning bot's profile (None = default profile's bot); Telegram DM chat_id == user_id for every bot
- ProfileRouteRejected RuntimeError raised when an explicit route matches a profile the gateway does not serve

## Concepts
- profile-based routing
- conjunctive matching
- specificity scoring
- WhatsApp identity alias expansion
- adapter profile scoping

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/profile_routing.py`

_Importance: 2 · Confidence: 1_
