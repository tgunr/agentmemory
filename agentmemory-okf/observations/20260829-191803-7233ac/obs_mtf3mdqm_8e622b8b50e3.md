---
type: CommandRun
title: Curator refused patch for user-owned skill 'classify'
description: skill_manage patch rejected: skill is not curator-managed
resource: agentmemory://observation/obs_mtf3mdqm_8e622b8b50e3
tags: ["skill management", "curator management", "user-owned skills", "autonomous curation", "MCP reload", "hermes curator adopt", "commandrun"]
timestamp: 2026-08-30T00:56:13.580286+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The curator tried to autonomously patch the 'classify' skill to fix outdated MCP reload instructions, but the patch was refused because the skill is user-owned and not curator-managed. The intended change would have replaced a non-existent `hermes mcp reload` CLI command with the correct `/reload-mcp now` chat command, warning about one-time prompt cache invalidation. To allow future autonomous patches, the user must run `hermes curator adopt classify`.

## Facts
- Tool: skill_manage with action=patch on skill 'classify'
- Patch attempted to replace `hermes mcp reload` CLI instruction with `/reload-mcp now` chat command
- Error: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt classify` to opt the skill into curation
- Note: `hermes mcp reload` does NOT exist in current Hermes; `/reload-mcp now` in desktop chat is the correct method

## Concepts
- skill management
- curator management
- user-owned skills
- autonomous curation
- MCP reload
- hermes curator adopt

## Files
- `skill: classify`

_Importance: 5 · Confidence: 1_
