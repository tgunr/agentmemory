---
type: discovery
title: Investigate environment variable and .env loading mechanisms
description: Searching for dotenv usage and profile config secret patterns
resource: agentmemory://observation/obs_mtbeulgn_05364c357f5f
tags: ["dotenv loading", "environment variable management", "secret management", "MCP configuration", "auth.env", "discovery"]
timestamp: 2026-08-27T10:59:27.907813+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 6
confidence: 1
---
# Summary

The user investigated how environment variables and secrets are managed within the Hermes agent. The search revealed that secrets are primarily managed via ~/.hermes/.env and that the current profile configuration uses literal API keys instead of environment variable references.

## Facts
- Secrets are prompted at install time and saved to ~/.hermes/.env
- mcp_catalog.py handles auth.env (list) and transport.env (mapping)
- hermes_cli/env_loader.py contains load_hermes_dotenv
- config.yaml contains literal API keys (e.g., GEMINI_API_KEY, OPENAI_API_KEY) rather than environment references

## Concepts
- dotenv loading
- environment variable management
- secret management
- MCP configuration
- auth.env

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/mcp_catalog.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/env_loader.py`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/.env`

_Importance: 6 · Confidence: 1_
