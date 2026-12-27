---
type: CommandRun
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage create discord-verification (social-media)
resource: agentmemory://observation/obs_mt31yva0_6a20fc26728a
tags: ["skill description length constraint", "Discord verification captcha", "Fire Pass invite-only access", "skill body vs description routing signal", "commandrun"]
timestamp: 2026-08-21T14:36:42.836656+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 5
confidence: 1
---
# Summary

Attempted to create a Discord verification skill via skill_manage, but creation failed because the description field was 105 characters, exceeding the 60-character system-prompt budget. The system requires descriptions to be a single sentence starting with the trigger and ending with a period, with all explanatory detail moved into the skill body. The skill content documents Discord captcha patterns and Fire Pass invite-only access details.

## Facts
- Action: create, category: social-media, name: discord-verification
- Error: description is 105 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- Instruction: move detail into skill body, keep description short
- Skill body covers Discord verification: attachments are usually reference images, puzzle is interactive buttons/grid in channel
- Common patterns: numbered grid 1→9, reaction-based, single Verify button, image-selection tile grids
- Fire Pass (Fireworks AI) is invite-only, $49/month, Kimi K2.5/K2.6 Turbo models, best lead is @FireworksAI_HQ t.co links on X, community hub r/opencodeCLI
- Reference file: references/firepass.md

## Concepts
- skill description length constraint
- Discord verification captcha
- Fire Pass invite-only access
- skill body vs description routing signal

## Files
- `references/firepass.md`

_Importance: 5 · Confidence: 1_
