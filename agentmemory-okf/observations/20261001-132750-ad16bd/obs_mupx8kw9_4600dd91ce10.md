---
type: discovery
title: Develop profile skills largely mirror default; 3 unique dirs
description: Inspected ~/.hermes/profiles/develop/skills vs default skills
resource: agentmemory://observation/obs_mupx8kw9_4600dd91ce10
tags: ["profile management", "skills directory", "Hermes profiles", "discovery"]
timestamp: 2026-10-01T19:22:42.247088+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Compared the develop profile's skills directory against the default skills directory. Most skill categories are shared/copied; only dogfood, hardware, and image-processing are unique to develop. No config, active-profile, or kanban references point to this profile, suggesting it may be an orphaned or manually created profile.

## Facts
- develop profile skills dir contains ~20+ categories matching default (agent-behavior, apple, autonomous-ai-agents, etc.)
- Only 3 skill dirs unique to develop: dogfood, hardware, image-processing
- No references to "develop" profile found in ~/.hermes/config.yaml
- No ~/.hermes/active-profile.json file present
- No "develop" references in ~/.hermes/kanban boards

## Concepts
- profile management
- skills directory
- Hermes profiles

## Files
- `/Users/davec/.hermes/profiles/develop/skills/`
- `/Users/davec/.hermes/skills/`

_Importance: 4 · Confidence: 1_
