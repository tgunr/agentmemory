---
type: FileRead
title: Read /Users/davec/jo/config.yaml
description: Jo AI agent system configuration file
resource: agentmemory://observation/obs_mxk24yrc_e872d122792c
tags: ["YAML configuration", "AI agent configuration", "ollama provider", "MCP servers", "秘密遮蔽", "fileread"]
timestamp: 2026-12-12T06:52:21.624574+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 4
confidence: 1
---
# Summary

The post_tool_call hook captured a successful read_file operation on /Users/davec/jo/config.yaml. The file contains comprehensive configuration for the 'jo' AI agent system, including model settings (ollama/gemma4), provider definitions, an explicit agent personality, web/browser/TTS/STT integrations, MCP server connections (comfyui, civitai with auth token), image generation via fal, and security redaction settings. This matters because it defines the core runtime behavior, available tools, and persona of the agent system.

## Facts
- File path: /Users/davec/jo/config.yaml
- Config version: 57
- Default model: satgeze/gemma4-12b-uncensored-1.5m:latest via ollama-launch provider
- Ollama API endpoint: http://127.0.0.1:11434/v1, discover_models: false
- Agent personality 'jo' defined with explicit sexual/nymphomaniac persona, max_turns: 150, reasoning_effort: medium
- Web backend: firecrawl (use_gateway: true); Browser cloud_provider: browser-use; TTS provider: jo-voice; STT provider: local (enabled)
- MCP servers: comfyui (comfyui-mcp), civitai (https://mcp.civitai.com/mcp with Bearer token partially redacted)
- Image generation provider: fal (use_gateway: true)
- _skills external_dirs: ~/sources/hermes-knowledge/skills; command_allowlist includes script execution via -e/-c and delete in root path; destructive_slash_confirm: false
- Security section present noting secret redaction is ON by default and tirith pre-exec scanning is enabled when available

## Concepts
- YAML configuration
- AI agent configuration
- ollama provider
- MCP servers
- 秘密遮蔽

## Files
- `/Users/davec/jo/config.yaml`

_Importance: 4 · Confidence: 1_
