---
type: CommandRun
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create action for 'api-key-testing' skill
resource: agentmemory://observation/obs_mthiarci_0dd67c36f129
tags: ["skill management", "API key testing", "endpoint probing", "auth-style sweep", "scope diagnosis", "commandrun"]
timestamp: 2026-08-31T17:22:37.936044+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Attempted to create the api-key-testing skill via skill_manage, but creation failed because the YAML description field was 125 characters, exceeding the 60-character system-prompt budget. The error instructs that descriptions must be a single sentence starting with the trigger word and ending with a period, and that longer descriptions get truncated to 57 chars plus ellipsis in the skill index. All detailed guidance should reside in the skill body instead.

## Facts
- Tool: skill_manage, action: create, skill name: api-key-testing
- Error: Description is 125 chars, exceeds the 60-char system-prompt budget for new skills
- Constraint: Description must be one sentence, trigger first, ends with a period
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- Resolution: Move descriptive detail into the skill body, keep description under 60 chars
- Skill body covers API key verification, endpoint discovery, auth-style sweep, scope diagnosis, and vendor notes including Abacus.ai

## Concepts
- skill management
- API key testing
- endpoint probing
- auth-style sweep
- scope diagnosis

## Files
- `references/abacus-ai.md`

_Importance: 5 · Confidence: 1_
