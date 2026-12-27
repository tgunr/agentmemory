---
type: CommandRun
title: skill_manage edit refused for discord-verification skill
description: read-before-write precondition not met before SKILL.md modification
resource: agentmemory://observation/obs_mt324w20_e0e23a46dbe5
tags: ["skill management", "read-before-write", "Discord verification captcha", "SKILL.md", "commandrun"]
timestamp: 2026-08-21T14:41:23.780703+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 5
confidence: 1
---
# Summary

An edit to the discord-verification skill via skill_manage was rejected because the existing SKILL.md content had not been loaded during the current review turn. The system enforces a read-before-write policy, requiring skill_view to be called first before any write can be retried with the retrieved content.

## Facts
- Tool: skill_manage, action: edit, name: discord-verification
- Result: success: false; error states refusing background curator edit because current SKILL.md content has not been loaded in this review turn
- Required remediation: call skill_view(name) for SKILL.md (or skill_view(name, file_path=...) for supporting file), then retry write using the returned content
- Flag returned: _read_before_write_required: true
- Attempted content frontmatter: name discord-verification, version 1.0.0, author Hermes Agent, license MIT, tags [discord, verification, captcha, social-media]

## Concepts
- skill management
- read-before-write
- Discord verification captcha
- SKILL.md

## Files
- `discord-verification`

_Importance: 5 · Confidence: 1_
