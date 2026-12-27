---
type: CommandRun
title: Failed curator patch for tq-serve-debug skill
description: skill_manage patch rejected: skill not curator-managed
resource: agentmemory://observation/obs_mtbn5cox_aade9f6a9c38
tags: ["skill management", "curator adoption", "autonomous curation", "user-owned skills", "launchd plist", "commandrun"]
timestamp: 2026-08-27T14:51:46.687193+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

An autonomous curator attempted to patch the tq-serve-debug skill to add TQ retirement procedures, but the patch was refused because the skill is user-owned and not curator-managed. The system requires explicit adoption via `hermes curator adopt tq-serve-debug` before autonomous modifications are permitted.

## Facts
- Tool: skill_manage with action=patch on skill 'tq-serve-debug'
- Error: Refusing background curator patch - skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Required remediation: Run `hermes curator adopt tq-serve-debug` to opt the skill in
- Rejected patch content: Added TQ retirement instructions (kill serve PIDs via lsof, mv launchd plist aside, remove turboquant provider from config.yaml, repurpose /tqNN quick_commands)

## Concepts
- skill management
- curator adoption
- autonomous curation
- user-owned skills
- launchd plist

_Importance: 4 · Confidence: 1_
