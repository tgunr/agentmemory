---
type: Error
title: Skill creation failed: missing YAML frontmatter in SKILL.md
description: Creating hermes-local-model-providers aborted and rolled back
resource: agentmemory://observation/obs_mtsssthm_fce2d0b9d393
tags: ["skill management", "YAML frontmatter", "Hermes local model providers", "Ollama", "llama.cpp", "launchd agent", "error"]
timestamp: 2026-09-08T15:02:04.613838+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 3
confidence: 1
---
# Summary

A skill creation for hermes-local-model-providers was attempted via skill_manage but was rejected because the SKILL.md content lacked the required YAML frontmatter starting with "---". The batch was aborted and any touched skills were rolled back. Retry requires prepending valid YAML frontmatter to the content before creating the skill.

## Facts
- Tool action: skill_manage create for skill "hermes-local-model-providers"
- Error: operations[0] failed — "SKILL.md must start with YAML frontmatter (---). See existing skills for format."
- Batch aborted; all touched skills rolled back; failed_index 0, completed_before_failure 0
- Intended skill content: local model providers in Hermes configured in hermes-agent.config.yaml, typically Ollama (local), llama.cpp, or custom inference servers
- Default Ollama served by com.davec.ollama-lan launchd agent on mini.local; net.polymicro.ollama disabled
- Models stored locally and accessible via /tq8,/tq14,/tq27 in agent memory
- Content stated to use "hermes mcp test" to see available providers

## Concepts
- skill management
- YAML frontmatter
- Hermes local model providers
- Ollama
- llama.cpp
- launchd agent

## Files
- `SKILL.md`
- `hermes-agent.config.yaml`

_Importance: 3 · Confidence: 1_
