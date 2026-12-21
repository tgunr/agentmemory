---
type: Error
title: Skill curation refused for user-owned macos-integrations
description: skill_manage tool rejected autonomous patch because created_by=None
resource: agentmemory://observation/obs_mtk8qgi9_9e68d84f44fb
tags: ["skill curation", "autonomous curation", "user-owned skills", "macos-integrations", "Apple Mail search", "emlx grep fallback", "Himalaya email search", "hermes curator adopt", "error"]
timestamp: 2026-09-02T15:18:12.748028+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

The skill_manage tool attempted autonomous curation patches on the user-owned "macos-integrations" skill, including adding Apple Mail search documentation and updating capability tables. The entire batch was refused because the skill is not curator-managed (created_by=None), blocking the file write for references/apple-mail-search.md and the productivity-tools email search syntax update. The user must explicitly adopt the skill via `hermes curator adopt macos-integrations` before autonomous curation can proceed.

## Facts
- skill_manage attempted to patch the user-owned skill "macos-integrations" and write references/apple-mail-search.md
- Operation failed: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt macos-integrations` to opt the skill in
- Refused macos-integrations patches included Apple Mail search/grep fallback docs and an apple-mail-search capabilities table row
- Refused productivity-tools patch documented Himalaya structured email search requiring field operators (from, to, subject, body, date, before, after, flag, not)
- Himalaya rejects bare keywords; Apple Mail on-disk fallback is grep ~/Library/Mail/V10/**/*.emlx with Python email parsing

## Concepts
- skill curation
- autonomous curation
- user-owned skills
- macos-integrations
- Apple Mail search
- emlx grep fallback
- Himalaya email search
- hermes curator adopt

## Files
- `references/apple-mail-search.md`
- `macos-integrations`
- `productivity-tools`

_Importance: 5 · Confidence: 1_
