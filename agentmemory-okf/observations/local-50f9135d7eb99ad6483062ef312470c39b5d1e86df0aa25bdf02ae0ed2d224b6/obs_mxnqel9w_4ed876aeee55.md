---
type: Error
title: Skill creation failed due to description length
description: Batch aborted for 'hermes-provider-failover'
resource: agentmemory://observation/obs_mxnqel9w_4ed876aeee55
tags: ["skill index constraints", "YAML configuration", "hermes provider failover", "error"]
timestamp: 2026-12-14T20:35:00.020593+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

An attempt to create a new skill named 'hermes-provider-failover' failed because the description exceeded the 60-character limit for the skill index. The system requires moving detailed information into the skill body and keeping the index description concise.

## Facts
- The skill description "Wire Hermes fallback providers: rank, enable plugins, add configs, validate, restart." is 85 characters.
- Skill index descriptions must be <= 60 characters.
- Skill description requirements: one sentence, trigger first, ends with a period, no repetition of category name.
- The batch operation was rolled back entirely.

## Concepts
- skill index constraints
- YAML configuration
- hermes provider failover

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
