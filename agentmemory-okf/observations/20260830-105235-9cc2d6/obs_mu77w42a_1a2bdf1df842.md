---
type: FileRead
title: /apply skill definition for applying /optimize suggestions
description: Read SKILL.md defining the /apply command for autonomous-ai-agents
resource: agentmemory://observation/obs_mu77w42a_1a2bdf1df842
tags: ["skill definition", "MCP server configuration", "stateful configuration changes", "user approval gating", "fileread"]
timestamp: 2026-09-18T17:13:18.992089+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Read the SKILL.md file for the /apply command in the autonomous-ai-agents Hermes skill. The skill applies the last /optimize suggestion by running optimize.py --apply-last, modifying MCP server enablement and model selection in live config.yaml. It is stateful and requires explicit user approval before executing.

## Facts
- Skill name: apply, version: 1.0.0, author: Hermes Agent, license: MIT
- Runs optimize.py --apply-last to apply the saved /optimize suggestion
- Changes include enabling/disabling MCP servers and switching model
- Writes live config.yaml in a stateful manner, gated behind user acceptance
- Requires explicit approval; triggered by /apply command or "accept the last optimize"

## Concepts
- skill definition
- MCP server configuration
- stateful configuration changes
- user approval gating

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/apply/SKILL.md`

_Importance: 4 · Confidence: 1_
