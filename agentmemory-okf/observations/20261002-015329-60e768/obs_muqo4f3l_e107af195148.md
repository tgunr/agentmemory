---
type: CommandRun
title: Skill count mismatch between volume and deployed hermes skills
description: Compared /Volumes/alpha/sources/hermes-knowledge vs ~/.hermes/skills
resource: agentmemory://observation/obs_muqo4f3l_e107af195148
tags: ["git repository", "skill deployment", "hermes knowledge base", "commandrun"]
timestamp: 2026-10-02T07:55:17.743547+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to verify if the hermes-knowledge volume is a git repo tracking autonomous-ai-agents skills, and to compare skill counts between the volume source and deployed location. The volume is a git repo at commit 44393d4 tracking 8 skills, while the deployed directory contains 38 skills, indicating the deployed environment has many more skills than what is present on the volume source.

## Facts
- Volume path: /Volumes/alpha/sources/hermes-knowledge
- Git repo head commit: 44393d4 "Share skill 'stuck-dialog-removal' from pro"
- Git tracks skills/autonomous-ai-agents/ including apply-show, apply, classify, hermes-workspace-context skills
- Volume skill count: 8 skills in skills/autonomous-ai-agents/
- Deployed skill count: 38 skills in ~/.hermes/skills/autonomous-ai-agents/
- Discrepancy: deployed has 30 more skills than volume source

## Concepts
- git repository
- skill deployment
- hermes knowledge base

## Files
- `/Volumes/alpha/sources/hermes-knowledge`
- `~/.hermes/skills/autonomous-ai-agents/`

_Importance: 5 · Confidence: 1_
