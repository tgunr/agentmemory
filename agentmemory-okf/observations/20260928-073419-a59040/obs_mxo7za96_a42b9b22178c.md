---
type: Error
title: Skill patch failed: nextcloud-admin not found
description: Attempted to update nextcloud-admin skill documentation
resource: agentmemory://observation/obs_mxo7za96_a42b9b22178c
tags: ["skill management", "Nextcloud Deck API", "OCS APIRequest header", "App passwords", "error"]
timestamp: 2026-12-15T04:46:58.986182+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

An attempt was made to patch the 'nextcloud-admin' skill with technical documentation for Nextcloud Deck API and authentication. The operation failed because the target skill was not found in the current profile, requiring a verification of available skills via skills_list().

## Facts
- Tool 'skill_manage' failed to execute a patch operation
- The skill 'nextcloud-admin' does not exist in the active 'default' profile
- The attempted update contained documentation regarding Nextcloud App passwords, Deck REST API usage, and OCS headers
- The operation was aborted and rolled back due to the missing skill

## Concepts
- skill management
- Nextcloud Deck API
- OCS APIRequest header
- App passwords

_Importance: 5 · Confidence: 1_
