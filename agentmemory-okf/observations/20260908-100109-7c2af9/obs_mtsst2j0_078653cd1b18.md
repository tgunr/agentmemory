---
type: Error
title: Skill creation failed: missing 'name' field in frontmatter
description: Attempt to create skill 'hermes-local-model-providers' was rolled back in a batch operation
resource: agentmemory://observation/obs_mtsst2j0_078653cd1b18
tags: ["skill frontmatter", "YAML frontmatter schema", "skill creation", "Ollama", "local model providers", "error"]
timestamp: 2026-09-08T15:02:16.327740+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 2
confidence: 1
---
# Summary

An attempt was made to create a skill documenting local model providers (Ollama via a launchd agent) in hermes-agent.config.yaml. The creation failed because the YAML frontmatter used 'Name' instead of the required 'name' field, so the entire batch rolled back. This indicates skill frontmatter requires an exact lowercase 'name' key.

## Facts
- The skill_manage create operation for skill 'hermes-local-model-providers' failed with: "Frontmatter must include 'name' field."
- The frontmatter provided only 'Name' and 'Description' fields; the required 'name' key was absent (case-sensitive mismatch likely).
- The operation batch was aborted and all touched skills were rolled back (completed_before_failure: 0).
- Intended skill content documented local model providers in hermes-agent.config.yaml, typically Ollama, llama.cpp, or custom servers; Ollama served by com.davec.ollama-lan launchd agent with net.polymicro.ollama disabled; models accessible via /tq8, /tq14, /tq27 in agent memory; suggested using hermes mcp test to see available providers.

## Concepts
- skill frontmatter
- YAML frontmatter schema
- skill creation
- Ollama
- local model providers

_Importance: 2 · Confidence: 1_
