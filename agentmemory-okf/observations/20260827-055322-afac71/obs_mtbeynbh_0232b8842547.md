---
type: CommandRun
title: Listed available skills via skills_list
description: Post-tool-call hook captured tool inventory output
resource: agentmemory://observation/obs_mtbeynbh_0232b8842547
tags: ["skills_list", "skill inventory", "tool capabilities", "commandrun"]
timestamp: 2026-08-27T11:02:36.931920+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 2
confidence: 1
---
# Summary

A skills_list tool call returned a comprehensive inventory of available skills with names, descriptions, and categories. The output covered skills for agent behavior, Apple ecosystem integration, autonomous AI agents, configuration management, and more, but was truncated before completion.

## Facts
- Tool: skills_list with empty input {} returned success: true
- Multiple skills returned across categories: agent-behavior, apple, autonomous-ai-agents, config, behavioral
- Sample skills: cross-profile-notification-patterns, dogfood, hermes-service-debugging, name-assistant, project-name-master, terminal-tool-selection
- Apple-related skills include: apple-notes, imessage, macos-computer-use
- Config-related skill: opencode-config covers ~/.config/opencode/opencode.jsonc MCP server block
- Output was truncated with "[...truncated]" indicating more skills exist beyond the visible list
- Timestamp: 2026-08-27T11:02:36.931920+00:00

## Concepts
- skills_list
- skill inventory
- tool capabilities

## Files
- `~/.config/opencode/opencode.jsonc`

_Importance: 2 · Confidence: 1_
