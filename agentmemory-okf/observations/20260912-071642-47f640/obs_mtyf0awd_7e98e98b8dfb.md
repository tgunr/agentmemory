---
type: Error
title: skill_manage batch patch failed: missing old_string on provider-catalogs
description: Attempted multi-skill patch of Kilo usage API docs and bettertouchtool guidance; first op aborted the batch
resource: agentmemory://observation/obs_mtyf0awd_7e98e98b8dfb
tags: ["skill_manage patch operations", "old_string requirement for patch", "skill rollback on batch failure", "Kilo usage API", "per-session usage tracking", "active session lease detection", "error"]
timestamp: 2026-09-12T13:22:36.201394+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A skill_manage batch attempted to document Kilo usage/API per-session tracking and bettertouchtool readout trimming. It failed on the first patch due to a missing exact old_string, so nothing was written and all edits were rolled back; the fix is to re-read the target files and supply verbatim old_string before retrying.

## Facts
- skill_manage was called with multiple patch operations across references/kilo-usage-api.md (name provider-catalogs) and the bettertouchtool skill.
- The first patch failed because old_string was required and was not present/exact; the batch was aborted and all touched skills were rolled back with no changes applied.
- Error instructs to read the target file first (read_file on SKILL.md or the named file_path), copy the snippet verbatim, then retry patch — explicitly forbidding falling back to action='write_file' since that rewrites the entire file and destroys unrelated content.
- Planned content for references/kilo-usage-api.md included a "Free vs paid model detection" section and "Per-session collector architecture": focused-session resolution via ~/.hermes/runtime/active_sessions.json leases plus newest last_activity_at in state.db sessions, session_model_usage table for per-session tokens, and the existing Kilo menu-bar deployment (collector ~/.hermes/scripts/kilo_usage.py, Swift NSStatusItem KiloUsageBar, LaunchAgent com.davec.kilousagebar.plist).
- Additional patches addressed bettertouchtool guidance for trimming label vs usage readouts by splitting provider and keeping the remainder.

## Concepts
- skill_manage patch operations
- old_string requirement for patch
- skill rollback on batch failure
- Kilo usage API
- per-session usage tracking
- active session lease detection

## Files
- `references/kilo-usage-api.md`

_Importance: 3 · Confidence: 1_
