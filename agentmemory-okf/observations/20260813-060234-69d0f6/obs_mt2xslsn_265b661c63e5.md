---
type: CommandRun
title: Refused patch for bundled skill apple-notes
description: skill_manage patch rejected: background curator cannot modify bundled skills
resource: agentmemory://observation/obs_mt2xslsn_265b661c63e5
tags: ["skill_manage", "bundled skill patch refusal", "background curator write lock", "commandrun"]
timestamp: 2026-08-21T12:39:52.148446+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 5
confidence: 1
---
# Summary

A post_tool_call observation recorded a failed skill_manage patch for the bundled skill 'apple-notes'. The system refused the modification because bundled skills cannot be patched by the background curator, blocking the attempted References section update.

## Facts
- Tool: skill_manage, action: patch, skill name: apple-notes
- Patch targeted the "## References" section, attempting to replace a pointer to references/osascript-templates.md with inline-ready template notes
- Output: success=false, error="Refusing background curator patch for bundled skill 'apple-notes'."

## Concepts
- skill_manage
- bundled skill patch refusal
- background curator write lock

## Files
- `apple-notes`
- `references/osascript-templates.md`

_Importance: 5 · Confidence: 1_
