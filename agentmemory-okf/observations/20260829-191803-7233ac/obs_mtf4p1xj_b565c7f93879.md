---
type: Error
title: skill_manage patch refused for classify skill
description: User-owned skill not opted into curator management
resource: agentmemory://observation/obs_mtf4p1xj_b565c7f93879
tags: ["curator management", "skill patching", "config editing pitfalls", "profile targeting", "error"]
timestamp: 2026-08-30T01:26:17.861899+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The background curator attempted to patch the classify skill with operational notes about config editing pitfalls, profile targeting via HERMES_HOME, and keyless servers defaulting to enabled, but the patch was refused because the skill is user-owned and not opted into curator management. No changes were applied; running `hermes curator adopt classify` would enable future curation.

## Facts
- Patch attempted to append config-edit, profile-targeting, and keyless-server notes to the classify skill
- Refused because skill 'classify' has created_by=None (not curator-managed)
- User-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt classify` to opt in
- No changes were applied to the skill

## Concepts
- curator management
- skill patching
- config editing pitfalls
- profile targeting

_Importance: 5 · Confidence: 1_
