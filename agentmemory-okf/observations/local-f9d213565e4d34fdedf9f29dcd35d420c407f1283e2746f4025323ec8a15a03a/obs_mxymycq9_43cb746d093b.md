---
type: Search
title: Searched Hermes agent codebase for YouTube references
description: Ran grep commands via execute_code hook to locate YouTube-related files
resource: agentmemory://observation/obs_mxymycq9_43cb746d093b
tags: ["YouTube content skill", "youtube 技能", "codebase grep search", "Hermes agent skills", "search"]
timestamp: 2026-12-22T11:43:51.537704+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

A search was conducted across the Hermes agent codebase to find all files referencing YouTube. The search revealed an existing bundled skill at skills/media/youtube-content/ with a fetch_transcript.py script and corresponding documentation in both English and Chinese. Additional references appear in onboarding materials, PM extras, and CI catalog files, indicating YouTube functionality is already integrated into the agent ecosystem.

## Facts
- Command used: hermes_tools.terminal with 4 grep/ls commands searching for 'youtube' in ~/.hermes/hermes-agent
- Found skills/media/youtube-content/ directory containing SKILL.md and scripts/fetch_transcript.py
- Documentation exists in apps/docs/content/en/user-guide/skills/bundled/media/media-youtube-content.md
- Chinese documentation exists at apps/docs/content/zh-Hans/user-guide/skills/bundled/media/media-youtube-content.md
- YouTube references also found in onboarding_text.py, session_rules/onboarding_first_tasks.py, pm/extras.py
- CI catalog import files (t.json, y.json, g.json) in scripts/ci/catalog_core_imports/ contain youtube references

## Concepts
- YouTube content skill
- youtube 技能
- codebase grep search
- Hermes agent skills

## Files
- `/home/davec/.hermes/hermes-agent/skills/media/youtube-content/SKILL.md`
- `/home/davec/.hermes/hermes-agent/skills/media/youtube-content/scripts/fetch_transcript.py`
- `/home/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/skills/bundled/media/media-youtube-content.md`
- `/home/davec/.hermes/hermes-agent/apps/docs/content/zh-Hans/user-guide/skills/bundled/media/media-youtube-content.md`
- `/home/davec/.hermes/hermes-agent/agent/onboarding_text.py`
- `/home/davec/.hermes/hermes-agent/pm/extras.py`

_Importance: 5 · Confidence: 1_
