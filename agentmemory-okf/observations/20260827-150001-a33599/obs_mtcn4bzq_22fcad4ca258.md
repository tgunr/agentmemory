---
type: file_edit
title: Updated session-transfer skill syntax
description: Added optional source profile to /session-transfer documentation and examples
resource: agentmemory://observation/obs_mtcn4bzq_22fcad4ca258
tags: ["Hermes skill documentation", "session transfer command syntax", "profile migration", "file_edit"]
timestamp: 2026-08-28T07:38:45.293228+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

The skill documentation for /session-transfer was updated to support an optional source profile argument. This makes explicit sessions clearer when the active source profile differs from the destination context. The edit completed successfully, though the file had been partially read previously.

## Facts
- Patch succeeded on /Users/davec/.hermes/skills/rare/session-transfer/SKILL.md.
- The slash syntax now includes an optional source_profile argument after target_profile and project_name.
- Documentation added a bullet defining source_profile as optional and required when using this outside that profile.
- Added example /session-transfer 20260706_175108_cf5f08 ai default work.
- Tool warned the file was last read with offset/limit pagination and should be re-read fully before overwriting.
- Lint was skipped because no linter exists for .md files.

## Concepts
- Hermes skill documentation
- session transfer command syntax
- profile migration

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`

_Importance: 5 · Confidence: 1_
