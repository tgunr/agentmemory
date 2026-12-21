---
type: Error
title: Skill creation failed: apple-music description exceeds 60-char limit
description: skill_manage create operation rejected; batch aborted and rolled back
resource: agentmemory://observation/obs_mtr3t4h4_c68bd5cfe34f
tags: ["skill management", "Apple Music automation", "MusicKit JS", "error"]
timestamp: 2026-09-07T10:34:42.276996+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

A skill_manage create operation for an "apple-music" media skill was rejected because its 175-character description exceeded the 60-character system-prompt budget. The entire batch was aborted and rolled back with zero skills completed. The detailed MusicKit JS automation pattern must be moved into the skill body while keeping the description to a single 60-character-or-fewer sentence.

## Facts
- Skill name: apple-music, category: media, action: create
- Description was 175 characters, exceeding the 60-character system-prompt budget
- Error: new skill descriptions must be one sentence, trigger first, ending with a period; detail must live in the skill body
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- Batch aborted, all touched skills rolled back; failed_index: 0, completed_before_failure: 0
- Failed skill content covered Apple Music automation via MusicKit JS v3 and Apple Music REST API (developer JWT, user token, search, top-songs, albums, batch playlist add)

## Concepts
- skill management
- Apple Music automation
- MusicKit JS

_Importance: 4 · Confidence: 1_
