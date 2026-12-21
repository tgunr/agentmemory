---
type: Error
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage batch create for hermes-macos-gateway-desktop-ops was rolled back entirely.
resource: agentmemory://observation/obs_mvumk5yo_4c8eec114a10
tags: ["skill_manage", "skill description length limit", "Hermes gateway ops", "launchd", "electron-builder codesign", "error"]
timestamp: 2026-10-30T07:02:20.202010+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 3
confidence: 1
---
# Summary

A skill_manage create operation failed because the description was too long for the 60-character skill index. The entire batch was rolled back, so no skill was written. Retry should use a short trigger-first description and move all operational detail into the skill body.

## Facts
- skill_manage create for skill 'hermes-macos-gateway-desktop-ops' in category devops failed validation.
- The provided description was 134 chars, but a skill description must fit the 60-char skill index.
- Description rules: one sentence, trigger first, ends with a period, and must not repeat the category name.
- The batch aborted and all touched skills were rolled back; completed_before_failure was 0 and failed_index was 0.
- The intended skill body documents Hermes gateway restart and desktop repack/deploy on Macs mini and pro, including launchd, npm run pack, asar checks, and SSH deploy to pro.local.

## Concepts
- skill_manage
- skill description length limit
- Hermes gateway ops
- launchd
- electron-builder codesign

_Importance: 3 · Confidence: 1_
