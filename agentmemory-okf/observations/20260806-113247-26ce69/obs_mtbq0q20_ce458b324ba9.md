---
type: Error
title: Skill creation failed: description exceeded 60-char budget
description: Creating "problem-remedy-kb" productivity skill rejected by validator
resource: agentmemory://observation/obs_mtbq0q20_ce458b324ba9
tags: ["skill creation", "description length limit", "skill routing signal", "knowledge base", "problem remedy troubleshooting", "error"]
timestamp: 2026-08-27T16:12:09.573829+00:00
source: agentmemory
session_id: 20260806_113247_26ce69
importance: 5
confidence: 1
---
# Summary

The agent attempted to create a "problem-remedy-kb" skill that logs and queries fixes for encountered problems, but the validator rejected it because the description was 75 characters, exceeding the 60-character system-prompt budget for skill descriptions. To succeed, the description must be shortened to a single trigger-first sentence ending in a period, with the longer explanatory detail kept in the skill body. The full intended skill content (file location, entry schema, add/query workflows, conventions) remains valid and can be reused on retry.

## Facts
- Tool call: skill_manage with action "create", category "productivity", name "problem-remedy-kb", version 1.0.0, author davec
- Failure: description was 75 chars; new skills must fit a 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates longer descriptions to 57 chars + "..." which destroys the routing signal; detail must move into the skill body
- Skill design: single markdown file at ~/knowledge-base/PROBLEMS-REMEDIES.md, one entry per problem, newest appended at end
- Intended entry schema: heading "## [CATEGORY] Short problem title" with Symptom, Cause, Remedy, Prevention (optional), Source (@session:cc/<id> or URL), Date added (YYYY-MM-DD)
- Category tags: CNC, Epoxy, UV-Printing, Finishing, Materials, Aspire, Software, Safety, Other
- Add workflow: prefer `patch` (old_string = last line of final entry, new_string = that line + new entry) for appends; `write_file` for restructuring; keep header block intact
- Query workflow: search_files with pattern = problem keyword, target = content, path = ~/knowledge-base/; summarize matches or say not found and offer research via web_search
- Conventions: actionable/specific remedies with exact setting values, always record Source for traceability, don't alter old entries' meaning — add a new entry noting supersession
- Skill tags: knowledge-base, problems, remedies, cnc, epoxy, troubleshooting, reference

## Concepts
- skill creation
- description length limit
- skill routing signal
- knowledge base
- problem remedy troubleshooting

## Files
- `~/knowledge-base/PROBLEMS-REMEDIES.md`
- `~/knowledge-base/`

_Importance: 5 · Confidence: 1_
