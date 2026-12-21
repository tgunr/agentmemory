---
type: Error
title: Curator refused write_file for user-owned skill
description: skill_manage attempted background curation of 'projects-use-workflow'
resource: agentmemory://observation/obs_mtdaeshd_d17017ea472c
tags: ["skill curation", "user-owned skills", "curator adopt", "__HERMES_CWD_ marker", "working directory relocation", "$@ flag forwarding", "error"]
timestamp: 2026-08-28T18:30:44.399996+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

The skill_manage tool tried a background write_file for skill 'projects-use-workflow' but was refused because the skill is user-owned (created_by=None) and not curator-managed. Autonomous curation cannot modify such skills unless they are first adopted via `hermes curator adopt projects-use-workflow`. The blocked content explained how `use` emits the `__HERMES_CWD_` runtime marker for cwd relocation and why `/pu` must forward flags via bare `$@` to preserve optional arguments like `--no-cd`.

## Facts
- Skill name: projects-use-workflow
- Skill is not curator-managed: created_by=None (user-owned)
- Refusal reason: user-owned skills are off-limits to autonomous curation
- Required action to opt in: run `hermes curator adopt projects-use-workflow`
- Blocked content documented `__HERMES_CWD_` marker parsing in `tools/environments/base.py` (`_cwd_marker`, `_extract_cwd_from_output`)
- `/pu` quick command originally hardcoded `--no-cd`; fix is to forward all args via bare `$@` instead of `"$1"`

## Concepts
- skill curation
- user-owned skills
- curator adopt
- __HERMES_CWD_ marker
- working directory relocation
- $@ flag forwarding

## Files
- `tools/environments/base.py`
- `skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
