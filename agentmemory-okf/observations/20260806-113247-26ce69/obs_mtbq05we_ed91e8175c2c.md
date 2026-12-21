---
type: Error
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create for "problem-remedy-kb" rejected by validation
resource: agentmemory://observation/obs_mtbq05we_ed91e8175c2c
tags: ["skill creation", "description length limit", "skill index truncation", "knowledge base maintenance", "troubleshooting reference", "CNC", "epoxy", "UV printing", "error"]
timestamp: 2026-08-27T16:11:43.450956+00:00
source: agentmemory
session_id: 20260806_113247_26ce69
importance: 4
confidence: 1
---
# Summary

The agent attempted to create a new skill named problem-remedy-kb documenting a workflow for capturing and querying CNC/epoxy/UV-printing problems and their remedies. The tool rejected it because the 274-character description far exceeds the 60-character system-prompt budget, which would truncate the routing signal in the skill index. The fix is to shorten the description to a single trigger-first sentence ending in a period and relocate the detail into the skill body, then retry.

## Facts
- Action: skill_manage create, category "productivity", name "problem-remedy-kb", version 1.0.0, author davec
- Error: description was 274 chars; new skills must fit a 60-char system-prompt budget
- Convention enforced: one sentence, trigger first, ends with a period
- Skill index truncates longer descriptions to 57 chars + '...', destroying routing signal
- Remedy per error: move detail into the skill body
- Intended skill purpose: maintain/query a personal problems-and-remedies knowledge base at ~/knowledge-base/PROBLEMS-REMEDIES.md
- Planned entry schema: Symptom, Cause, Remedy, Prevention, Source, Date added
- Planned categories: CNC, Epoxy, UV-Printing, Finishing, Materials, Aspire, Software, Safety, Other
- Planned add method: write_file (full overwrite) or patch (append after last line); query via search_files targeting content in ~/knowledge-base/

## Concepts
- skill creation
- description length limit
- skill index truncation
- knowledge base maintenance
- troubleshooting reference
- CNC
- epoxy
- UV printing

## Files
- `~/knowledge-base/PROBLEMS-REMEDIES.md`
- `~/knowledge-base/`

_Importance: 4 · Confidence: 1_
