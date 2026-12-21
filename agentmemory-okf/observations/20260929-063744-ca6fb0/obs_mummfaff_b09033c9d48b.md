---
type: Error
title: Refused autonomous patch of user-owned skill dxf-colorize
description: skill_manage post_tool_call hook
resource: agentmemory://observation/obs_mummfaff_b09033c9d48b
tags: ["skill curation", "autonomous curation refusal", "hermes curator adopt", "user-owned skill", "error"]
timestamp: 2026-09-29T11:56:40.964454+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

The curator attempted to autonomously patch the dxf-colorize skill with a version bump, dependency/self-heal notes, render verification, and DXF version handling, but skill_manage refused because the skill is user-owned (created_by='learn'), not curator-managed. Autonomous curation is blocked until the skill is adopted via `hermes curator adopt dxf-colorize`.

## Facts
- skill_manage attempted 4 patch operations on skill 'dxf-colorize'
- Patch 1: bump version from 1.0 to 1.1
- Patch 2: extended dependency/self-heal description (pyenv 3.13.2 re-exec when site deps missing)
- Patch 3: added pixel census verification for outline render (PIL → np.asarray → Counter)
- Patch 4: added DXF R2000/AC1015 true-color limitation note and doc.dxfversion bump to AC1018
- Operation failed: skill is not curator-managed; created_by='learn'
- Error message: user-owned skills are off-limits to autonomous curation
- Suggested remedy: run `hermes curator adopt dxf-colorize` to opt the skill in

## Concepts
- skill curation
- autonomous curation refusal
- hermes curator adopt
- user-owned skill

_Importance: 3 · Confidence: 1_
