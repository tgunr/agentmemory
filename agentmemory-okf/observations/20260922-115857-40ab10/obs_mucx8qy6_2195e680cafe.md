---
type: Search
title: Search for telegram bot token and multiplex patterns in hermes skills
description: Searched /Users/davec/.hermes for token and multiplex references
resource: agentmemory://observation/obs_mucx8qy6_2195e680cafe
tags: ["secret multiplexing", "bot token configuration", "cross-context polling", "event stream multiplexing", "シークレットマルチプレクシング", "search"]
timestamp: 2026-09-22T17:01:49.802098+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 4
confidence: 1
---
# Summary

A file search was run in the hermes skills directory to locate references to Telegram bot tokens and multiplexing patterns. Two SKILL.md files matched: one discussing secret multiplexing with environment variable fallback, and another advising against multiplexing event streams in favor of bounded cross-context polling. This surfaces relevant configuration and architecture context for secret handling and UI profile event distribution.

## Facts
- Pattern searched: TELEGRAM_BOT_TOKEN|telegram:\n  token|bot_token|bot_token_env|profile_routes|multiplex
- Total matches: 2 across 2 files
- Match 1: /Users/davec/.hermes/skills/configuration/hermes-secrets/SKILL.md line 20 — secret-multiplexing falls back to os.environ when OFF
- Match 2: /Users/davec/.hermes/skills/autonomous-ai-agents/desktop-ui-profile-pulse/SKILL.md line 260 — advises against multiplexing event streams, recommends periodic cross-context poll
- Warning: pattern contains \n; multiline mode (-U) enabled automatically

## Concepts
- secret multiplexing
- bot token configuration
- cross-context polling
- event stream multiplexing
- シークレットマルチプレクシング

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-secrets/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/desktop-ui-profile-pulse/SKILL.md`

_Importance: 4 · Confidence: 1_
