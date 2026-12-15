---
type: Error
title: Skill patch failed: non-curator managed skill
description: Attempt to update software-methodology skill
resource: agentmemory://observation/obs_mske0xt8_2d80b5517a5c
tags: ["skill management", "autonomous curation", "permission error", "error"]
timestamp: 2026-08-08T13:06:37.471088+00:00
source: agentmemory
session_id: 20260808_075315_ed73a0
importance: 5
confidence: 1
---
# Summary

An attempt was made to patch the 'software-methodology' skill with new scaffolding and verification workflows. The operation failed because the skill is not under curator management, requiring explicit adoption via the CLI.

## Facts
- Tool 'skill_manage' with action 'patch' failed
- Skill 'software-methodology' is user-owned (created_by=None)
- Autonomous curation is prohibited for non-curator-managed skills
- Error message: "Refusing background curator patch... Run `hermes curator adopt software-methodology` to opt it in."

## Concepts
- skill management
- autonomous curation
- permission error

## Files
- `/Users/davec/.hermes/profiles/develop/skills/software-development/software-methodology/SKILL.md`

_Importance: 5 · Confidence: 1_
