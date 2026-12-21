---
type: Error
title: skill_view failed: skill 'classify' does not exist
description: Requested skill name not present in available skill registry
resource: agentmemory://observation/obs_mt4mqo5u_5de06de32551
tags: ["skill registry lookup", "tool error handling", "skills_list", "error"]
timestamp: 2026-08-22T17:05:58.481107+00:00
source: agentmemory
session_id: 20260822_103133_6ba7dd
importance: 2
confidence: 1
---
# Summary

A skill_view invocation for a skill named "classify" failed because no such skill is registered. The error response enumerated the 20 currently available skills and recommended calling skills_list to confirm names before retrying, indicating the correct name must be chosen from that list.

## Facts
- Tool call: skill_view with name "classify" returned success=false
- Error message: "Skill 'classify' not found."
- Available skills: dogfood, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, bettertouchtool, macos-computer-use, macos-integrations, agentmemory-hermes-integration, computer-use, hermes-agent, hermes-self-hosted, hermes-webui, hermes-workspace-context, mcp-router-guide, merge-reconciler, ollama-provider-troubleshooting, project-workspace-setup, uncensored-llm-models
- Tool hint suggests using skills_list to enumerate all available skills

## Concepts
- skill registry lookup
- tool error handling
- skills_list

_Importance: 2 · Confidence: 1_
