---
type: Error
title: Skill creation failed: description too long
description: Batch aborted due to validation error on 'hermes-provider-failover'
resource: agentmemory://observation/obs_mxnqevwx_904a8d3bcfc2
tags: ["skill index constraints", "batch rollback", "YAML configuration", "Hermes provider failover", "error"]
timestamp: 2026-12-14T20:35:13.809482+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

An attempt to create a new skill for Hermes provider failover configuration failed during validation. The description provided was too long for the skill index, triggering a batch rollback.

## Facts
- The skill 'hermes-provider-failover' failed to create because its description (66 chars) exceeds the 60-character limit.
- Skill index constraints: must be one sentence, trigger first, end with a period, and not repeat the category name.
- The operation was a batch, and all touched skills were rolled back.

## Concepts
- skill index constraints
- batch rollback
- YAML configuration
- Hermes provider failover

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
