---
type: file_edit
title: Updated verification checklist in SKILL.md
description: projects-use-workflow skill documentation enhanced with runtime marker checks
resource: agentmemory://observation/obs_mtdaafor_db0d1e6dadc7
tags: ["verification checklist", "runtime marker", "projects.py use command", "--no-cd flag", "file_edit"]
timestamp: 2026-08-28T18:27:21.192052+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

The verification checklist in SKILL.md was expanded to include runtime marker (__HERMES_CWD_X__) checks alongside the human-readable CD: marker. The update clarifies that --no-cd must suppress both marker types and adds an end-to-end step verifying terminal-tool integration with backend cwd auto-relocation. This improves test coverage for the projects.py use command's dual-marker output behavior.

## Facts
- Patched /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- Added step 1b verifying __HERMES_CWD_X__ marker emits 2 times (open+close)
- Updated step 2 to verify --no-cd suppresses both ^CD: and __HERMES_CWD_ markers (expect 0)
- Added step 6 for end-to-end verification via terminal tool with backend self.cwd auto-relocation
- Verify harness expects 126/126 across 9 script(s)
- Lint skipped: no linter for .md files
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- verification checklist
- runtime marker
- projects.py use command
- --no-cd flag

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 5 · Confidence: 1_
