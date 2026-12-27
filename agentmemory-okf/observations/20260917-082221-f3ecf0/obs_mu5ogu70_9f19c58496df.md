---
type: Error
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create action for 'apple-messages-evidence' (category: apple)
resource: agentmemory://observation/obs_mu5ogu70_9f19c58496df
tags: ["skill_manage create action", "skill description length limit (60 chars)", "Apple Messages chat.db forensic export", "attributedBody NSKeyedArchiver blob extraction", "Apple epoch date conversion (2001-01-01)", "error"]
timestamp: 2026-09-17T15:21:47.480441+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the 'apple-messages-evidence' skill because its YAML description was 215 characters, exceeding the 60-character system-prompt budget. The entire batch was aborted and all skills rolled back. The error instructs to keep the description to one sentence (trigger first, ends with period) and move detailed content into the skill body.

## Facts
- Attempted to create skill 'apple-messages-evidence' via skill_manage create action
- Rejected: YAML description is 215 chars; system-prompt budget is 60 chars (one sentence, trigger first, ends with period)
- Skill index truncates descriptions over 60 chars to 57 chars + '...', destroying routing signal
- Batch aborted, all touched skills rolled back; completed_before_failure: 0, failed_index: 0
- Required fix: move long description detail into skill body; keep YAML description to one short sentence
- Skill content covers chat.db forensic export, attributedBody blob diagnosis, Apple epoch (2001-01-01) date math, and chronological transcript formatting for court evidence

## Concepts
- skill_manage create action
- skill description length limit (60 chars)
- Apple Messages chat.db forensic export
- attributedBody NSKeyedArchiver blob extraction
- Apple epoch date conversion (2001-01-01)

## Files
- `skill index (system prompt budget)`

_Importance: 5 · Confidence: 1_
