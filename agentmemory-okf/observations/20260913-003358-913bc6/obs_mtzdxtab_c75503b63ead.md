---
type: Error
title: Skill patch failed: both content and old_string/new_string supplied
description: Patch operation on skill hermes-cron rejected; batch aborted and rolled back
resource: agentmemory://observation/obs_mtzdxtab_c75503b63ead
tags: ["skill_manage patch", "skill patching API error", "atomic rollback", "Hermes cron", "error"]
timestamp: 2026-09-13T05:40:26.621838+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 4
confidence: 1
---
# Summary

The skill_manage patch for hermes-cron failed because it mixed the full-rewrite content parameter with an old_string/new_string replacement; the tool accepts only one form. The batch was aborted and all touched skills were rolled back, so no changes were applied. The operation must be retried using either a complete content rewrite or targeted old_string/new_string edits.

## Facts
- Tool: skill_manage; operation action=patch on skill 'hermes-cron'
- The patch supplied a full SKILL.md via content instead of old_string/new_string replacement
- Error: Pass EITHER content (full SKILL.md rewrite) OR old_string/new_string (targeted replacement), not both.
- Batch aborted; all touched skills rolled back
- failed_index: 0; completed_before_failure: 0
- The intended skill covered Hermes cron jobs failing due to inference-config drift, pinning provider/model via 'hermes cron edit', and jobs.json snapshots

## Concepts
- skill_manage patch
- skill patching API error
- atomic rollback
- Hermes cron

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
