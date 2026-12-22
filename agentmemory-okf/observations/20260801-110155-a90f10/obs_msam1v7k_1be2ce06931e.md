---
type: Error
title: skill_manage rejected write_file: skill missing in profile 'ai'
description: post_tool_call hook during Hermes provider doc write attempt
resource: agentmemory://observation/obs_msam1v7k_1be2ce06931e
tags: ["Hermes provider registration", "skill_manage", "profile-aware configuration", "llama.cpp", "Ollama GGUF", "error"]
timestamp: 2026-08-01T16:53:35.932312+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

The skill_manage tool attempted to write a Hermes provider registration guide but failed because no skill was found in the active 'ai' profile. The documentation details how to register OpenAI-compatible local servers (llama.cpp, vLLM, Ollama) as Hermes providers under named profiles, including mandatory 64K context windows and Ollama GGUF integration.

## Facts
- Tool invoked: skill_manage with action=write_file
- Error returned: Skill '' not found in active profile 'ai'; create with action='create'
- Intended file path: references/he... (path truncated in input)
- Documentation topic: Hermes Custom Provider Registration (profile-aware)
- Key content: profile config path, write-guarded config edits, provider invocation syntax, 64K context floor, Ollama GGUF symlinking, launchd persistence

## Concepts
- Hermes provider registration
- skill_manage
- profile-aware configuration
- llama.cpp
- Ollama GGUF

## Files
- `references/he`

_Importance: 3 · Confidence: 1_
