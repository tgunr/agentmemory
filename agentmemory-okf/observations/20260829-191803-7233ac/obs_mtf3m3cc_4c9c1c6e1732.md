---
type: Error
title: skill_manage patch failed: skill not found in default profile
description: Attempted to patch autonomous-ai-agents/classify documentation
resource: agentmemory://observation/obs_mtf3m3cc_4c9c1c6e1732
tags: ["skill management", "HERMES_HOME profile configuration", "apply_classify.py", "multi-profile trap", "error"]
timestamp: 2026-08-30T00:56:00.104405+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The skill_manage tool attempted to patch documentation for autonomous-ai-agents/classify, inserting a warning about the HERMES_HOME multi-profile trap where apply_classify.py can write to the wrong profile's config. The operation failed because the skill does not exist in the active 'default' profile, suggesting the skill may be under a different profile or path. The system advised using skills_list() to discover available skills.

## Facts
- Tool skill_manage was called with action "patch" on skill "autonomous-ai-agents/classify"
- Active profile was "default"; the skill was not found in that profile
- Error returned: "Skill 'autonomous-ai-agents/classify' not found in active profile 'default'. Use skills_list() to see available skills."
- Patch intended to add a MULTI-PROFILE TRAP warning about HERMES_HOME and apply_classify.py writing to the wrong profile config

## Concepts
- skill management
- HERMES_HOME profile configuration
- apply_classify.py
- multi-profile trap

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
