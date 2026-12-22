---
type: Search
title: Session search found model selection routing context
description: post_tool_call hook for session_search with query "prompt request task user asked"
resource: agentmemory://observation/obs_mt4h4rgu_54388a6d84dc
tags: ["model routing", "provider selection", "cost-efficient model selection", "Kilo Nous Ollama", "Hermes profile model popup override", "search"]
timestamp: 2026-08-22T14:28:58.249634+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

A session_search query for "prompt request task user asked" returned a prior session about building cost-efficient model selection routing across Kilo, Nous, and Ollama providers. The session resulted in creation of a "model-selection-routing" skill and included tool calls for skill discovery, file searching, reading existing skill docs, and skill creation, indicating this was a prior agentic workflow to solve the same provider/model auto-selection problem.

## Facts
- Tool: session_search, query: "prompt request task user asked", detail: adaptive, limit: 8, mode: discover
- Found session 20260721_061945_d50974 titled "Selecting cost-efficient models across Kilo Nous Ollama" from July 21, 2026
- Session used model stepfun/step-3.7-flash:free via TUI source
- Matched assistant message 25499 discusses default routing table and task detection for Kilo/Nous/Ollama providers
- Skill "model-selection-routing" v1.0.0 was created for prompt-time model routing across Kilo, Nous, and Ollama
- Tool calls observed in session: skills_list, search_files on /Users/davec/.hermes/skills, read_file of ollama-management/SKILL.md, skill_manage create
- User wanted auto model selection instead of manual popup override in Hermes profile settings

## Concepts
- model routing
- provider selection
- cost-efficient model selection
- Kilo Nous Ollama
- Hermes profile model popup override

## Files
- `/Users/davec/.hermes/skills/ollama/ollama-management/SKILL.md`
- `/Users/davec/.hermes/skills`

_Importance: 5 · Confidence: 1_
