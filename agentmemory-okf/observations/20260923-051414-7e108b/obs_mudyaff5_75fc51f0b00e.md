---
type: CommandRun
title: Fetched OpenRouter llms.txt and searched for automatic features
description: Downloaded OpenRouter documentation index and grepped for "auto" entries
resource: agentmemory://observation/obs_mudyaff5_75fc51f0b00e
tags: ["OpenRouter", "llms.txt", "automatic model routing", "agent SDK", "commandrun"]
timestamp: 2026-09-23T10:18:53.966486+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

The agent downloaded OpenRouter's llms.txt documentation index (466 lines) and searched for lines containing "auto". This revealed a broad set of automated capabilities across routing, features, agent SDK, and cookbook guides, useful for understanding OpenRouter's automation surface area.

## Facts
- curl fetched https://openrouter.ai/docs/llms.txt to /tmp/or_llms.txt (466 lines)
- Found 20 auto-related entries including Model Fallbacks, Auto Exacto, Auto Router, Response Healing, Workspace Budgets, Custom Classifiers, Sensitive Info Guardrail, SCIM Group Mappings
- Agent SDK entries: Call Model, Tools, Async Tools with automatic execution features
- Cookbook entries: Auto-approve permission prompts with Jev, Automatic Code Review, Build Your Own Headless Agent, Enhance Image Generation with Presets

## Concepts
- OpenRouter
- llms.txt
- automatic model routing
- agent SDK

## Files
- `/tmp/or_llms.txt`

_Importance: 4 · Confidence: 1_
