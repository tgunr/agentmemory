---
type: FileRead
title: Read Hermes config.yaml memory, delegation, goals, skills sections
description: Lines 483-522 of 1146 in ~/.hermes/config.yaml covering agent memory, subagent delegation and skill settings
resource: agentmemory://observation/obs_mtbk9gvb_9c16b7c7a61d
tags: ["YAML configuration", "agent memory settings", "subagent delegation limits", "skills directory configuration", "agentmemory provider", "fileread"]
timestamp: 2026-08-27T13:30:59.877493+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 3
confidence: 1
---
# Summary

Inspected the mid-file portion of the Hermes agent config to review memory, delegation, goals, and skills behavior. Key findings: agentmemory is the memory provider with 4096-char memory and 1375-char user profile limits, delegation defaults to inheriting the parent model/toolsets with up to 10 concurrent children and depth 1, and skills are loaded from an external knowledge repo with several skills disabled. The read was truncated, so the disabled-skills list and remaining sections need further reading at offset 523.

## Facts
- File is 1146 lines total, 26354 bytes; this read showed lines 483-522 and was truncated (continue at offset=523)
- memory: memory_enabled=true, user_profile_enabled=true, write_approval=false, memory_char_limit=4096, user_char_limit=1375, nudge_interval=10, provider=agentmemory, flush_min_turns=6
- delegation: model/provider/base_url/api_key/api_mode all empty strings, reasoning_effort empty
- delegation: inherit_mcp_toolsets=true, max_iterations=250, child_timeout_seconds=600, max_concurrent_children=10, max_spawn_depth=1, orchestrator_enabled=true, subagent_auto_approve=false
- prefill_messages_file is empty
- goals: max_turns=20
- skills: external_dirs=[~/sources/hermes-knowledge/skills], template_vars=true, inline_shell=false, inline_shell_timeout=10, guard_agent_created=false, write_approval=false, creation_nudge_interval=15
- skills.disabled list begins with airtable, apple-reminders, arxiv, ascii-art (list continues past line 522)

## Concepts
- YAML configuration
- agent memory settings
- subagent delegation limits
- skills directory configuration
- agentmemory provider

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
