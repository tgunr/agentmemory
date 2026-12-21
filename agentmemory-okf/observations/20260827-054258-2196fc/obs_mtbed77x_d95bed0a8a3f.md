---
type: CommandRun
title: Python skill category and MCP server delta analysis across Hermes profiles
description: Ran inline Python script comparing ~/.hermes/skills categories and MCP server configs between global and per-profile directories
resource: agentmemory://observation/obs_mtbed77x_d95bed0a8a3f
tags: ["skill category delta analysis", "Hermes profile configuration comparison", "~/.hermes/skills directory structure", "MCP server configuration consistency", "commandrun"]
timestamp: 2026-08-27T10:45:56.290802+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script was executed to compare skill category availability and MCP server configurations across multiple Hermes profiles against the global ~/.hermes/ configuration. The results show significant skill category gaps in all profiles compared to the global 62 categories, with the default profile being nearly empty (2 categories). Several profiles also have profile-only categories not present globally. The MCP server and external_dirs consistency sections were truncated in the output.

## Facts
- Global ~/.hermes/skills/ contains 62 skill categories
- Profiles analyzed: ai, cc, default, develop, ollama, personal, ranch, shop (output truncated)
- ai profile: 45 local categories, missing 17 global categories including agents-sdk, cloudflare, durable-objects, wrangler
- cc profile: 42 local categories, missing 21 global categories; PROFILE-ONLY: tooling
- default profile: only 2 local categories, missing 60 of 62 global categories
- develop profile: 44 local categories, missing 21 global categories; PROFILE-ONLY: hardware, image-processing, web
- ollama profile: 41 local categories, missing 22 global categories; PROFILE-ONLY: red-teaming
- personal profile: 40 local categories, missing 23 global categories; PROFILE-ONLY: mcp-router-guide
- ranch profile: 41 local categories, missing 23 global categories; PROFILE-ONLY: kilocode-debug, red-teaming
- Script also intended to report MCP server delta and external_dirs consistency but output was truncated before those sections

## Concepts
- skill category delta analysis
- Hermes profile configuration comparison
- ~/.hermes/skills directory structure
- MCP server configuration consistency

## Files
- `~/.hermes/skills`
- `~/.hermes/profiles/*/skills`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 5 · Confidence: 1_
