---
type: Error
title: Patch edit to SKILL.md failed due to escape-drift
description: Tool: patch on /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md
resource: agentmemory://observation/obs_mtoivkzj_6e5a53739c73
tags: ["patch tool escape-drift", "tool-call serialization artifact", "SKILL.md documentation edit", "cron job provider_snapshot model_snapshot pinning", "error"]
timestamp: 2026-09-05T15:13:12.696766+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A patch tool call attempted to extend the Pitfalls section of SKILL.md with guidance about cron job snapshots and model switches, but failed because the old_string/new_string contained backslash-escaped quotes that did not match the actual file content. The error indicates a serialization artifact and instructs the agent to re-read the file and resubmit without escaping double-quote characters.

## Facts
- Tool returned success=false with error: Escape-drift detected
- old_string and new_string contained literal sequence '\\\"' but the matched region of the file did not
- Error is attributed to tool-call serialization artifact where a quote got prefixed with a spurious backslash
- Suggested fix: re-read the file with read_file and pass old_string/new_string without backslash-escaping '\"' characters
- The patch intended to add a pitfall about cron jobs with stale provider_snapshot/model_snapshot failing closed after a global model switch
- New pitfall also advises inspecting ~/.hermes/cron/jobs.json and pinning jobs with hermes cron edit --provider --model

## Concepts
- patch tool escape-drift
- tool-call serialization artifact
- SKILL.md documentation edit
- cron job provider_snapshot model_snapshot pinning

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 4 · Confidence: 1_
