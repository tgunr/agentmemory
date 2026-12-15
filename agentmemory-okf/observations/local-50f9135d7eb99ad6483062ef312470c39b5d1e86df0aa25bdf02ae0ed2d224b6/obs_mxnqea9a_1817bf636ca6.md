---
type: Error
title: Skill creation failed: Description too long
description: Attempted to create 'hermes-provider-failover' skill
resource: agentmemory://observation/obs_mxnqea9a_1817bf636ca6
tags: ["skill indexing constraints", "YAML configuration", "provider failover", "batch rollback", "error"]
timestamp: 2026-12-14T20:34:45.742772+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

An attempt to create a new skill 'hermes-provider-failover' failed because the description exceeded the 60-character limit for the skill index. This caused a batch rollback of all attempted operations in this task.

## Facts
- The skill description "Wire Hermes model/provider fallback chain: set fallback_providers, enable provider plugins, add provider configs, validate and restart." is 135 characters.
- Skill index descriptions must be <= 60 characters.
- The description must be one sentence, start with the trigger, and end with a period without repeating the category name.
- The batch operation failed and all touched skills were rolled back.

## Concepts
- skill indexing constraints
- YAML configuration
- provider failover
- batch rollback

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
