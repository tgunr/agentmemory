---
type: Error
title: Skill update failed due to invalid name format
description: patch operation on 'personal-assistant:pa-setup' aborted
resource: agentmemory://observation/obs_mxokkiw6_0a5dadf93e67
tags: ["skill naming conventions", "atomic batch operations", "validation error", "error"]
timestamp: 2026-12-15T10:39:25.350522+00:00
source: agentmemory
session_id: local-7a62d75ce943f691f2c9347f93e9fe34a3728edb5a321b9b7d0907fe43644c14
importance: 5
confidence: 1
---
# Summary

An attempt to patch the 'personal-assistant:pa-setup' skill failed because the skill name contains an invalid colon character. This caused a batch abort and a complete rollback of the requested operations.

## Facts
- The skill name 'personal-assistant:pa-setup' is rejected by the system.
- Valid skill names must only use lowercase letters, numbers, hyphens, dots, and underscores.
- The skill name must start with a letter or digit.
- The colon (:) character in 'personal-assistant:pa-setup' triggered the validation error.
- The entire batch operation was rolled back upon failure.

## Concepts
- skill naming conventions
- atomic batch operations
- validation error

_Importance: 5 · Confidence: 1_
