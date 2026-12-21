---
type: CommandRun
title: Failed autonomous patch to skill 'classify'
description: skill_manage action=patch refused: skill not curator-managed
resource: agentmemory://observation/obs_mtf3mdr6_cd451aa276af
tags: ["skill management", "curator adoption", "HERMES_HOME", "multi-profile configuration", "autonomous curation", "commandrun"]
timestamp: 2026-08-30T00:56:13.600210+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The autonomous curator attempted to patch the 'classify' skill to add documentation about a multi-profile configuration trap involving HERMES_HOME, but the patch was refused because the skill is user-owned and not curator-managed. Autonomous curation cannot modify user-owned skills without explicit adoption via `hermes curator adopt classify`.

## Facts
- Skill name: classify
- Action attempted: patch to document multi-profile HERMES_HOME trap
- Error: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt classify` to opt the skill in
- Patch warned that apply_classify.py honors HERMES_HOME and writes to ~/.hermes/config.yaml (default profile) if unset, which may be invisible to the desktop app's active profile
- Patch recommended detecting active profile by matching enabled MCP servers across profiles, then applying with explicit HERMES_HOME

## Concepts
- skill management
- curator adoption
- HERMES_HOME
- multi-profile configuration
- autonomous curation

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 4 · Confidence: 1_
