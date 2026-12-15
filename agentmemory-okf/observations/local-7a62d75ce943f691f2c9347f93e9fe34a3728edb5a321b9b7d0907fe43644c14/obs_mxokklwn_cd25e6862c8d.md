---
type: Error
title: Skill management patch failure
description: Attempt to patch 'pa-setup' skill via skill_manage
resource: agentmemory://observation/obs_mxokklwn_cd25e6862c8d
tags: ["skill management", "patch operation", "profile management", "memory retrieval", "error"]
timestamp: 2026-12-15T10:39:29.255514+00:00
source: agentmemory
session_id: local-7a62d75ce943f691f2c9347f93e9fe34a3728edb5a321b9b7d0907fe43644c14
importance: 5
confidence: 1
---
# Summary

An attempt to update the 'pa-setup' skill with new logic for handling status flows and memory retrieval failed because the skill does not exist in the current 'free' profile. This prevents the update of instructions related to manual_skill loading and user_memory paths.

## Facts
- The tool call 'skill_manage' failed with a patch operation.
- Error message: Skill 'pa-setup' not found in active profile 'free'.
- The operation attempted to update instructions regarding status checks, session handling, and CoS priority retrieval.
- All touched skills were rolled back due to the failure.

## Concepts
- skill management
- patch operation
- profile management
- memory retrieval

_Importance: 5 · Confidence: 1_
