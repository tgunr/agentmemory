---
type: Search
title: Listed 10 devops skills from skills registry
description: skills_list query filtered by category=devops
resource: agentmemory://observation/obs_mupwfcbt_546a4e313365
tags: ["devops skills registry", "kanban lifecycle", "skill_view lookup", "search"]
timestamp: 2026-10-01T18:59:58.120564+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

A skills_list call filtered by the devops category returned 10 registered skills covering infrastructure tasks such as Docmost password resets, Hermes cron and plugin management, MCP server relocation, reverse-proxy debugging, Kanban orchestrator/worker guidance, SDLC review, and shell command patterns. The observation establishes which devops skills are available and that skill_view(name) is needed to retrieve full skill content, tags, and linked files. agent/prompt_builder.py is referenced as the source of the auto-injected KANBAN_GUIDANCE for workers.

## Facts
- Query returned success:true with count:10 under category devops
- Skills returned: docmost-password-reset, hermes-cron-troubleshooting, hermes-plugin-management, kanban-orchestrator, kanban-worker, mcp-server-relocation, reverse-proxy-debug, reverse-proxy-triage, sdlc-review, shell-command-patterns
- Hint instructs to use skill_view(name) to see full content, tags, and linked files
- KANBAN_GUIDANCE lifecycle is injected from agent/prompt_builder.py into kanban worker system prompts

## Concepts
- devops skills registry
- kanban lifecycle
- skill_view lookup

## Files
- `agent/prompt_builder.py`

_Importance: 4 · Confidence: 1_
