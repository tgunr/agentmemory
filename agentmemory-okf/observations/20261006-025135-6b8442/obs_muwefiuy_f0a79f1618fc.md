---
type: Error
title: Skill create failed: description exceeds 60-char budget
description: project-context skill creation aborted and rolled back by validation
resource: agentmemory://observation/obs_muwefiuy_f0a79f1618fc
tags: ["skill management", "AGENTS.md", "description budget", "token discipline", "project context", "rollback", "error"]
timestamp: 2026-10-06T08:10:36.727971+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The agent attempted to create a software-development skill named project-context to document AGENTS.md scaffolding, token-efficient discovery, and verification procedures. Validation rejected the create operation because the 108-character description exceeded the 60-character system-prompt budget, and the whole batch was rolled back. The skill must be retried with a one-sentence description of at most 60 characters, with the triggering condition first and a trailing period, while moving further detail into the skill body.

## Facts
- Tool: skill_manage, action=create, category=software-development, skill name=project-context, version=1.0.0.
- Skill content covered scaffolding AGENTS.md for projects, batching discovery commands, token discipline, and verification via references/verification.md.
- Creation failed because the description was 108 chars, exceeding the 60-char system-prompt budget.
- System message: descriptions over budget are truncated to 57 chars + '...', destroying the routing signal; detail should move into the skill body.
- failed_index=0; completed_before_failure=0; the entire batch was aborted and all touched skills were rolled back.

## Concepts
- skill management
- AGENTS.md
- description budget
- token discipline
- project context
- rollback

## Files
- `AGENTS.md`
- `templates/agents-md.md`
- `references/verification.md`

_Importance: 5 · Confidence: 1_
