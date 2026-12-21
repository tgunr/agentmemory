---
type: Error
title: Skill creation failed: description exceeds 60-char index limit
description: skill_manage create 'va-disability-benefits' (category: legal) rejected
resource: agentmemory://observation/obs_mw91n5ct_11f44dacdfe2
tags: ["skill index", "skill management", "skill creation validation", "description length constraint", "error"]
timestamp: 2026-11-09T09:13:20.089566+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the va-disability-benefits legal skill because its description was 61 characters, one over the 60-character skill index limit. The entire batch was rolled back with zero skills completed, requiring the description to be shortened and detail moved into the skill body.

## Facts
- Skill name: va-disability-benefits; category: legal; action: create
- Description field was 61 characters: "Read VA rating letters; advise on TDIU work and income rules."
- Limit: skill index description must fit 60 chars, be one sentence, trigger first, end with a period, and not repeat the category name
- Batch aborted; all touched skills rolled back; completed_before_failure: 0

## Concepts
- skill index
- skill management
- skill creation validation
- description length constraint

## Files
- `skill_manage`

_Importance: 5 · Confidence: 1_
