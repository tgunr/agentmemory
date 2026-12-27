---
type: Error
title: Curator write_file refused for user-owned skill 'optimize'
description: skill_manage tool output rejecting background curation
resource: agentmemory://observation/obs_mtlpbtyj_d912650d17ba
tags: ["autonomous curation", "skill management", "user-owned skills", "skill adoption", "error"]
timestamp: 2026-09-03T15:50:29.993062+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The autonomous curator tried to write a reference document for the 'optimize' skill, but the skill_manage tool refused because the skill is user-owned (created_by=None) and not curator-managed. The system blocks autonomous curation of user-owned skills and recommends adopting the skill first via `hermes curator adopt optimize`.

## Facts
- skill_manage attempted write_file to references/apply-model-switch.md for skill 'optimize'
- Error: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt optimize` to opt the skill in
- The rejected file documents `/apply --apply-last` behavior: MCP toggle, model switch + gateway restart, prompt replay echo
- Deadlock warning: auto-re-submitting via `hermes chat --resume latest` from inside `/apply` targets the same gateway subprocess

## Concepts
- autonomous curation
- skill management
- user-owned skills
- skill adoption

## Files
- `references/apply-model-switch.md`

_Importance: 4 · Confidence: 1_
