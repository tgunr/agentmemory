---
type: Error
title: skill_manage patch refused: SKILL.md not loaded in review turn
description: Tool: skill_manage, action: patch, name: local-model-providers
resource: agentmemory://observation/obs_mt92v2kt_75507bfb3fb7
tags: ["skill_manage read-before-write", "local-model-providers SKILL.md", "port selection heuristic", "profile-scoped slash commands", "error"]
timestamp: 2026-08-25T19:48:22.345712+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected a background curator patch to local-model-providers/SKILL.md because the file's current content had not been loaded during this review turn. The system enforces a read-before-write constraint: skill_view must be called first to retrieve the file, after which the patch can be retried with the returned content. The rejected patch would have expanded documentation covering slash-command scoping, free-port selection, port synchronization across configuration files, config write-protection bypasses, and health-check stall behavior.

## Facts
- Tool skill_manage with action "patch" targeted /Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md
- Patch was refused: current SKILL.md content not loaded in this review turn (_read_before_write_required: true)
- Required remediation: call skill_view(name) to load content, then retry the write using the returned content
- Attempted patch would add port selection heuristic, multi-location port sync pitfall (6+ locations), ~/.hermes/config.yaml write-protection workarounds, and /health stall pitfall

## Concepts
- skill_manage read-before-write
- local-model-providers SKILL.md
- port selection heuristic
- profile-scoped slash commands

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md`

_Importance: 5 · Confidence: 1_
