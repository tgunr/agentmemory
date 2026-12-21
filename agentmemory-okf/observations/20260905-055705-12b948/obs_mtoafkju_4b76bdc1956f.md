---
type: Error
title: Curator refused to patch user-owned visual-design skill
description: skill_manage patch rejected: skill not curator-managed
resource: agentmemory://observation/obs_mtoafkju_4b76bdc1956f
tags: ["curator-managed skills", "user-owned skills", "skill adoption", "Hermes chat widgets", "CSS form control theming", "error"]
timestamp: 2026-09-05T11:16:48.604878+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 4
confidence: 1
---
# Summary

The autonomous curator attempted to patch the visual-design skill with documentation about Hermes chat-embedded widget pitfalls, but the operation was refused because the skill is user-owned (created_by=None) and not curator-managed. The system enforces that user-owned skills are off-limits to autonomous curation unless explicitly adopted via `hermes curator adopt visual-design`.

## Facts
- Tool: skill_manage with action "patch" on skill "visual-design"
- Error: Refusing background curator patch for skill 'visual-design': the skill is not curator-managed (created_by=None). User-owned skills are off-limits to autonomous curation.
- Suggested remediation: run `hermes curator adopt visual-design` to opt the skill into curator management
- Patch content documented pitfalls for Hermes Chat-Embedded Widgets (form control theming, opt-out comments, curl/grep for external site styles)

## Concepts
- curator-managed skills
- user-owned skills
- skill adoption
- Hermes chat widgets
- CSS form control theming

## Files
- `visual-design`

_Importance: 4 · Confidence: 1_
