---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: discord-verification skill in social-media category
resource: agentmemory://observation/obs_mt31wn8m_a9992d0a859c
tags: ["skill management", "description length constraint", "Discord verification", "Fire Pass invite-only access", "captcha patterns", "error"]
timestamp: 2026-08-21T14:34:59.106362+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 4
confidence: 1
---
# Summary

The user attempted to create a "discord-verification" skill via skill_manage, but creation failed because the description was 242 characters, exceeding the 60-character budget. The system requires a one-sentence description starting with the trigger and ending with a period; longer text is truncated to 57 chars plus ellipsis, which destroys the routing signal. All detailed content about Discord captcha patterns and Fire Pass invite mechanics must be moved into the skill body.

## Facts
- Skill name: discord-verification; category: social-media
- Description was 242 chars, exceeding the 60-char system-prompt budget
- Required format: one sentence, trigger first, ends with a period
- Longer descriptions are truncated to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body instead of the description
- Content covered Discord verification patterns: numbered grid, reaction-based, Verify button, image-selection captchas
- Content covered Fire Pass (Fireworks AI): $49/month, Kimi K2.5/K2.6 Turbo, 256k context, invite-only, dedicated API key
- Fire Pass best public lead: t.co link from @FireworksAI_HQ on X; community hub: r/opencodeCLI on Reddit
- Referenced file: references/firepass.md

## Concepts
- skill management
- description length constraint
- Discord verification
- Fire Pass invite-only access
- captcha patterns

## Files
- `references/firepass.md`

_Importance: 4 · Confidence: 1_
