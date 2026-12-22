---
type: Error
title: Skill patch for api-key-testing refused: SKILL.md not loaded
description: post_tool_call hook attempted a background curator patch on the api-key-testing skill
resource: agentmemory://observation/obs_mthic47c_322ef69283bd
tags: ["skill management", "SKILL.md", "read-before-write", "skill patch", "API key testing", "error"]
timestamp: 2026-08-31T17:23:41.254035+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 2
confidence: 1
---
# Summary

A background curator attempted to patch the api-key-testing skill but was blocked because the relevant SKILL.md content was not loaded in the current review turn. The patch would have inserted a When to Use section, but the write must be retried only after explicitly loading the skill file with skill_view.

## Facts
- skill_manage action=patch targeted skill 'api-key-testing'
- old_string was '## Standard flow'; new_string adds a '## When to Use' section
- The new section covers API key verification, vendor endpoint/auth shapes when docs are thin or paywalled, and diagnosing bad key vs wrong endpoint vs wrong style vs restricted scope
- Patch was refused because the current SKILL.md content had not been loaded in this review turn
- Response set _read_before_write_required to true and advised calling skill_view(name) or skill_view(name, file_path=...) before retrying the write

## Concepts
- skill management
- SKILL.md
- read-before-write
- skill patch
- API key testing

_Importance: 2 · Confidence: 1_
