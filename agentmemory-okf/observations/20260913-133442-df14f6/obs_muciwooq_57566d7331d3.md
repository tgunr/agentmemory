---
type: file_edit
title: Patched texas-landlord-tenant skill with expanded user preferences and pitfalls
description: 5 patch operations applied to the skill file
resource: agentmemory://observation/obs_muciwooq_57566d7331d3
tags: ["Texas landlord-tenant law", "eviction procedure", "skill management", "tenant communication tone", "payment reconciliation", "notice requirements", "file_edit"]
timestamp: 2026-09-22T10:20:32.375379+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 6
confidence: 1
---
# Summary

The texas-landlord-tenant skill file was updated with 5 patch operations. User Preferences were significantly expanded with output path rules, file creation conventions, communication tone guidance, evidence format requirements, cash payment reconciliation, trailer/barn access distinctions, and parallel track execution. The Pitfalls section was also patched with detailed technical and legal pitfalls covering date filtering, message export edge cases, tenancy law, and notice requirements.

## Facts
- Skill "texas-landlord-tenant" patched 5 times via skill_manage, all succeeded
- User Preferences expanded: default output path /Users/davec/Downloads/ as markdown; preferred folder /Users/davec/Documents/Eviction/ with SSH fallback to /Users/davec/Downloads/Eviction/
- Preference: create new files rather than modifying existing ones (print queue/slicer profile tracking by filename)
- Preference: factual non-threat language in tenant comms; avoid "face charges"; use "missing camera is now part of the police report"
- Preference: court evidence in both markdown and print-ready HTML
- Preference: cash payments require reconciliation table of paid/missed dates and total owed; gaps are evidence of non-payment
- Preference: distinguish living trailer on rented pad from other trailer/vehicle blocking barn entrance; latter not covered by tenancy
- Preference: run eviction, small-claims, and trespass-report tracks in parallel when facts support each
- Pitfalls patched include: Apple epoch date filter sign, RCS/iMessage empty text fields, outgoing messages handle_id 0, post-notice payment resets tenancy, self-help prohibited, text notice insufficient, 3-day notice scope, barn access must be written, forwarding address handling

## Concepts
- Texas landlord-tenant law
- eviction procedure
- skill management
- tenant communication tone
- payment reconciliation
- notice requirements

## Files
- `texas-landlord-tenant`

_Importance: 6 · Confidence: 1_
