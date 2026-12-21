---
type: FileRead
title: Read kilo.jsonc config: Apple FM provider and permissions
description: Lines 597-646 of /Users/davec/.config/kilo/kilo.jsonc
resource: agentmemory://observation/obs_mujtkf7k_f936dcb80d6c
tags: ["AI SDK provider configuration", "JSONC config file", "Apple FM / Hermes aux provider", "permission model", "MCP server permissions", "fileread"]
timestamp: 2026-09-27T12:53:19.229980+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

Read a slice of the kilo.jsonc configuration revealing the Apple FM aux provider setup and permission grants. The Apple FM provider exposes local Apple Foundation Models via an OpenAI-compatible endpoint on localhost:8001, configured as a system model with no tool calling or reasoning. The config also broadly permits shell, edit, and MCP server operations including redmine issue management.

## Facts
- File: /Users/davec/.config/kilo/kilo.jsonc, 964 total lines, 27315 bytes
- Read offset 597, limit 50; returned lines 597-646, truncated
- Provider "apple-fm" (Apple FM) is a Hermes aux provider: local Apple FM launchd daemon on :8001, Foundation Models on Neural Engine, no VRAM contention with local LLMs
- apple-fm uses npm package @ai-sdk/openai-compatible with baseURL http://localhost:8001/v1
- System model "Apple FM (system)": tool_call false, reasoning false, temperature false, attachment false, limit context 128000 / output 4096
- Permission section (from line 619) allows read/glob/grep/list/external_directory/edit/bash/skill/task and several redmine-mcp-server_* functions

## Concepts
- AI SDK provider configuration
- JSONC config file
- Apple FM / Hermes aux provider
- permission model
- MCP server permissions

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 4 · Confidence: 1_
