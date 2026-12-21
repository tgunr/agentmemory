---
type: Error
title: Skill creation failed: description exceeds 60-char index limit
description: Batch aborted, all touched skills rolled back
resource: agentmemory://observation/obs_mxlwkxep_8cd21efa8867
tags: ["skill description length limit", "batch rollback", "hermes skills", "error"]
timestamp: 2026-12-13T13:52:21.025565+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

A batch to create the "launchd-service-restore" skill and patch "hermes-cron-jobs" was aborted because the skill description was 198 characters, exceeding the 60-character skill index limit. The error requires a one-sentence description starting with the trigger, ending with a period, and not repeating the category name; details should move into the skill body. All touched skills were rolled back.

## Facts
- Skill "launchd-service-restore" create failed: description is 198 chars; skill index allows max 60 chars
- Constraint: description must be one sentence, trigger first, ends with period, without repeating category name
- Batch aborted; patch on "hermes-cron-jobs" also rolled back
- Category: autonomous-ai-agents; task_id: 960fed47-c059-4fd5-9d95-b1c928320021
- Guidance: move description detail into the skill body

## Concepts
- skill description length limit
- batch rollback
- hermes skills

## Files
- `~/.hermes/profiles/<profile>/cron/output/<job_id>/<timestamp>.md`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`

_Importance: 5 · Confidence: 1_
