---
type: FileRead
title: Read Kilo config file
description: /Users/davec/.config/kilo/kilo.json
resource: agentmemory://observation/obs_mujtdlrv_cdceaecb8091
tags: ["Kilo config", "MCP server", "Xcode mcpbridge", "rapidmlx provider", "Qwen model", "fileread"]
timestamp: 2026-09-27T12:48:01.144645+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 2
confidence: 1
---
# Summary

Read the Kilo application configuration file. It defines an enabled local Xcode MCP bridge and a rapidmlx provider pointing to a local OpenAI-compatible endpoint hosting a Qwen 3.5 4B 4-bit model. Useful for understanding available MCP tools and model routing.

## Facts
- File contains JSON config with schema https://app.kilo.ai/config.json
- MCP server "xcode" configured as local command ["xcrun", "mcpbridge"], enabled true
- Provider "rapidmlx" uses baseURL http://localhost:8000/v1
- Model "qwen3.5-4b-4bit" named "Qwen 3.5 4B 4Bit" under rapidmlx provider
- File is 25 lines, 419 bytes, not truncated

## Concepts
- Kilo config
- MCP server
- Xcode mcpbridge
- rapidmlx provider
- Qwen model

## Files
- `/Users/davec/.config/kilo/kilo.json`

_Importance: 2 · Confidence: 1_
