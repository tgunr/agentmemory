---
type: file_write
title: Created "problem-remedy-kb" skill for logging problems and fixes
description: New productivity skill documents a markdown knowledge base at ~/knowledge-base/PROBLEMS-REMEDIES.md
resource: agentmemory://observation/obs_mtbq117q_81ab1b2472d6
tags: ["knowledge base skill", "problems and remedies logging", "skill_manage create", "markdown append via patch", "search_files content query", "Hermes skill authoring conventions", "troubleshooting reference", "file_write"]
timestamp: 2026-08-27T16:12:24.035530+00:00
source: agentmemory
session_id: 20260806_113247_26ce69
importance: 5
confidence: 1
---
# Summary

Created a new productivity skill that instructs the agent to proactively log problems and their working remedies into ~/knowledge-base/PROBLEMS-REMEDIES.md, and to look them up when a user asks about a familiar symptom. The skill defines a fixed entry schema, category tags, patch-based append workflow, and search-based query workflow. Skill creation succeeded with three advisory lint warnings about missing license, hermes metadata, and a "## When to Use" section that could be fixed via skill_manage patch.

## Facts
- Skill name: problem-remedy-kb, version 1.0.0, author davec, category productivity
- Created at /Users/davec/.hermes/profiles/cc/skills/productivity/problem-remedy-kb/SKILL.md
- Knowledge base lives in a single markdown file: ~/knowledge-base/PROBLEMS-REMEDIES.md, one entry per problem, newest appended at end
- Entry schema: heading "## [CATEGORY] Short problem title" plus Symptom, Cause, Remedy, Prevention (optional), Source, Date added (YYYY-MM-DD)
- Category tags: CNC, Epoxy, UV-Printing, Finishing, Materials, Aspire, Software, Safety, Other
- Add via write_file (full overwrite) or preferred patch with old_string = last line of final entry; keep header block intact
- Query via search_files with pattern = problem keyword, target = content, path = ~/knowledge-base/
- Conventions: actionable/specific remedies with exact settings, always record Source (session id @session:cc/<id>, URL, or where learned), never alter meaning of old entries — supersede with a new entry
- Tags declared: knowledge-base, problems, remedies, cnc, epoxy, troubleshooting, reference
- Lint warnings (advisory, non-blocking): missing 'license' frontmatter, missing metadata.hermes.{tags, related_skills}, no '## When to Use' section

## Concepts
- knowledge base skill
- problems and remedies logging
- skill_manage create
- markdown append via patch
- search_files content query
- Hermes skill authoring conventions
- troubleshooting reference

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/problem-remedy-kb/SKILL.md`
- `~/knowledge-base/PROBLEMS-REMEDIES.md`

_Importance: 5 · Confidence: 1_
