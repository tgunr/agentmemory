---
type: Error
title: Curator patch refused for user-owned skill 'optimize'
description: skill_manage patch declined because skill is not curator-managed
resource: agentmemory://observation/obs_mtf3mdrr_7ad91c43c87d
tags: ["curator-managed skills", "autonomous curation refusal", "skill adoption", "hermes curator adopt", "error"]
timestamp: 2026-08-30T00:56:13.621739+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

An autonomous curator attempted to patch the user-owned skill 'optimize' by inserting caveats about the MCP toggle writing live config.yaml, HERMES_HOME multi-profile behavior, and /reload-mcp usage. The patch was refused because the skill is not curator-managed (created_by=None), enforcing that user-owned skills cannot be autonomously curated. The system recommends `hermes curator adopt optimize` to opt the skill into curator management.

## Facts
- Tool: skill_manage with action=patch targeting skill 'optimize'
- Patch attempted to replace '## Related commands' with caveats about MCP toggle live config.yaml writes, HERMES_HOME multi-profile trap, and /reload-mcp behavior
- Result: success=false; refused because created_by=None (skill not curator-managed)
- User-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt optimize` to opt the skill in

## Concepts
- curator-managed skills
- autonomous curation refusal
- skill adoption
- hermes curator adopt

_Importance: 4 · Confidence: 1_
