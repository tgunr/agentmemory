---
type: Error
title: Skill 'hermes-slash-command-dispatch' not found
description: skill_view lookup failed; listed available skills instead
resource: agentmemory://observation/obs_mt4iygh4_3ffaa361eeac
tags: ["skill lookup", "available skills listing", "error"]
timestamp: 2026-08-22T15:20:03.301210+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 2
confidence: 1
---
# Summary

A skill_view call for "hermes-slash-command-dispatch" failed because no such skill exists. The response returned the full list of available skills and suggested using skills_list. The caller may need to retry with a different skill name or use skills_list to discover the correct one.

## Facts
- Requested skill name: hermes-slash-command-dispatch
- Lookup returned success=false with error "Skill 'hermes-slash-command-dispatch' not found."
- Available skills include: dogfood, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, bettertouchtool, macos-computer-use, macos-integrations, agentmemory-hermes-integration, computer-use, hermes-agent, hermes-self-hosted, hermes-webui, hermes-workspace-context, mcp-router-guide, merge-reconciler, ollama-provider-troubleshooting, project-workspace-setup, uncensored-llm-models
- Hint suggests using skills_list to see all available skills

## Concepts
- skill lookup
- available skills listing

_Importance: 2 · Confidence: 1_
