---
type: Error
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create for "problem-remedy-kb" rejected for overly long description
resource: agentmemory://observation/obs_mtbq0hj1_3dffea465b4e
tags: ["skill creation", "skill description length limit", "skill routing signal", "knowledge base maintenance", "problems and remedies", "markdown documentation", "search_files", "patch vs write_file", "error"]
timestamp: 2026-08-27T16:11:58.523080+00:00
source: agentmemory
session_id: 20260806_113247_26ce69
importance: 5
confidence: 1
---
# Summary

The agent tried to create a new "problem-remedy-kb" skill documenting a personal problems-and-remedies knowledge base at ~/knowledge-base/PROBLEMS-REMEDIES.md, but the call was rejected because the skill description was 153 characters versus the 60-character system-prompt budget for new skills. The skill body content (schema, categories, add/query workflows) was written in full but the description must be shortened to a single trigger-first sentence ending with a period, with the detail kept in the body.

## Facts
- Attempted action: skill_manage create, category "productivity", name "problem-remedy-kb", version 1.0.0, author davec
- Error: description was 153 chars; new skills must fit a 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Rationale: the skill index truncates descriptions longer than 57 chars + '...', destroying the routing signal
- Remediation guidance: move detail into the skill body
- Intended skill purpose: maintain/query a personal problems-and-remedies knowledge base
- Planned storage: ~/knowledge-base/PROBLEMS-REMEDIES.md, one entry per problem, newest appended at end
- Entry schema: [CATEGORY] title, Symptom, Cause, Remedy, Prevention (optional), Source, Date added (YYYY-MM-DD)
- Category tags: CNC, Epoxy, UV-Printing, Finishing, Materials, Aspire, Software, Safety, Other
- Write strategy: prefer patch for small appends (old_string = last line of final entry, new_string = that line + new entry); use write_file when restructuring; keep header block intact
- Query strategy: search_files with pattern = problem keyword, target = content, path = ~/knowledge-base/
- Conventions: actionable/specific remedies with exact settings, always record Source traceable to session, append superseding entries rather than editing old ones, keep file human-readable
- Skill tags: knowledge-base, problems, remedies, cnc, epoxy, troubleshooting, reference

## Concepts
- skill creation
- skill description length limit
- skill routing signal
- knowledge base maintenance
- problems and remedies
- markdown documentation
- search_files
- patch vs write_file

## Files
- `~/knowledge-base/PROBLEMS-REMEDIES.md`

_Importance: 5 · Confidence: 1_
