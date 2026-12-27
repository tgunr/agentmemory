---
type: CommandRun
title: Inspected llama.cpp provider config across all Hermes profiles
description: Ran Python script reading YAML configs from /Users/davec/.hermes/profiles
resource: agentmemory://observation/obs_msaxtj8g_6c9e77327110
tags: ["llama.cpp provider configuration", "Hermes profiles", "YAML config inspection", "llamacpp", "commandrun"]
timestamp: 2026-08-01T22:23:02.548075+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

A Python script inspected llama.cpp provider settings across all Hermes profile config.yaml files. Every profile consistently points to the same local llama.cpp server at 127.0.0.1:8081/v1 using model llama3.2:3b with a 65536 context window, confirming uniform provider configuration across the profile set.

## Facts
- Command executed from /tmp with PYTHONPATH unset, using ruamel.yaml to load config.yaml files
- 9 profiles checked: default, personal, develop, cc, ollama, ranch, shop, pveroot, ai
- All 9 profiles have config.yaml with llamacpp provider configured
- All profiles use api=http://127.0.0.1:8081/v1, model=llama3.2:3b, context_length=65536
- Exit code 0; command was flagged for heredoc script execution and auto-approved by smart approval

## Concepts
- llama.cpp provider configuration
- Hermes profiles
- YAML config inspection
- llamacpp

## Files
- `/Users/davec/.hermes/profiles`

_Importance: 3 · Confidence: 1_
