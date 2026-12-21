---
type: Observation
title: Patched problem-remedy-kb SKILL.md with When to Use section
description: Skill 'problem-remedy-kb' updated to instruct agent to ADD/QUERY problem-and-remedy entries proactively
resource: agentmemory://observation/obs_mtbq1dec_9b2bc42793cc
tags: ["skill_manage patch", "problem-remedy-kb", "SKILL.md", "proactive knowledge base maintenance", "session_search", "observation"]
timestamp: 2026-08-27T16:12:39.826174+00:00
source: agentmemory
session_id: 20260806_113247_26ce69
importance: 4
confidence: 1
---
# Summary

A skill-document patch added a "When to Use" section to the problem-remedy-kb skill, encoding proactive knowledge-capture behavior so remedies are logged immediately rather than on request. This matters because it makes the personal problem/remedy reference self-maintaining and determines when the agent should search it before rediscovering fixes.

## Facts
- Tool: skill_manage with action 'patch' on skill name 'problem-remedy-kb'; patch reported success with 1 replacement.
- Old string was the skill's intro paragraph followed by '## Where it lives'; the new string inserts a '## When to Use' section between them.
- New section defines ADD (log a problem plus working remedy immediately, including from this chat, past sessions via session_search, or forum/doc/video sources) and QUERY (consult when user asks about a known issue or describes a familiar symptom) triggers.
- Explicit rule: do not wait to be reminded; log a fix as soon as it is found.
- Returned _change object echoed old/new snippets, both truncated at '## …', confirming the insertion location.

## Concepts
- skill_manage patch
- problem-remedy-kb
- SKILL.md
- proactive knowledge base maintenance
- session_search

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
