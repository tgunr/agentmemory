---
type: Error
title: Skill write refused: not curator-managed
description: Attempt to write scripts/transfer_session.py via skill_manage was blocked by ownership policy
resource: agentmemory://observation/obs_mt9zjayz_f6c90da5b69d
tags: ["Hermes agent skills", "curator management", "skill adoption", "SQLite state.db profile migration", "error"]
timestamp: 2026-08-26T11:03:00.681737+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 3
confidence: 1
---
# Summary

An attempt to save a new Hermes session-transfer script through skill_manage was rejected because the skill is user-owned rather than curator-managed. The write did not occur; adopting the skill with the curator command is required before autonomous writes can proceed.

## Facts
- Tool call was skill_manage action write_file targeting file scripts/transfer_session.py for skill 'hermes-session-hygiene'
- Operation failed because the skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt hermes-session-hygiene` to opt the skill in
- Intended script content: a Python tool to copy a Hermes session row and messages between profile state.db files, relabeling the source profile_name and best-effort rebuilding the target FTS index

## Concepts
- Hermes agent skills
- curator management
- skill adoption
- SQLite state.db profile migration

## Files
- `scripts/transfer_session.py`

_Importance: 3 · Confidence: 1_
