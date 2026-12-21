---
type: CommandRun
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create for discord-verification in social-media category
resource: agentmemory://observation/obs_mt31ya4d_88b60ca425ea
tags: ["skill creation", "Discord verification", "captcha", "social media", "skill_manage", "commandrun"]
timestamp: 2026-08-21T14:36:15.417077+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 5
confidence: 1
---
# Summary

Attempted to create a discord-verification skill in the social-media category, but creation was rejected because the description field was 88 characters, over the 60-character limit. The system requires short, trigger-first descriptions ending with a period, with all detail placed in the skill body. The skill content documents common Discord captcha/verification patterns and Fire Pass invite specifics.

## Facts
- Action: create, category: social-media, name: discord-verification
- Error: description is 88 chars, exceeding the 60-char system-prompt budget
- System requires description to be one sentence, trigger-first, ending with a period
- Skill index truncates long descriptions to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body instead of the description field
- Content covers Discord verification patterns: numbered grids, reaction-based, Verify buttons, image-selection captchas
- References references/firepass.md for full Fire Pass research notes

## Concepts
- skill creation
- Discord verification
- captcha
- social media
- skill_manage

## Files
- `references/firepass.md`

_Importance: 5 · Confidence: 1_
