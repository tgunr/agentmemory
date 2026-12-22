---
type: FileRead
title: Read MCP servers config from Hermes worker profile
description: /Users/davec/.hermes/profiles/worker/config.yaml
resource: agentmemory://observation/obs_mx8z0flv_afa0bd48d8ba
tags: ["MCP servers", "Model Context Protocol", "Hermes profile configuration", "YAML configuration", "fileread"]
timestamp: 2026-12-04T12:39:23.395694+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

The agent read the Hermes worker profile MCP configuration file, which declares 16 Model Context Protocol servers with their execution commands, arguments, enabled states, and environment variable references. The config reveals a local-first MCP setup mixing npm, uvx, bunx, and direct binary execution, with sensitive values referenced as shell variables rather than stored in plaintext. This matters as infrastructure context for the agent's tool ecosystem.

## Facts
- Configuration declares 16 MCP servers including agentmemory, git, atlassian, zen, brave-search, and puppeteer
- Servers are launched via npx, uvx, bunx, direct binaries, and Python virtual environments
- Environment variables use placeholder syntax (e.g., ${AGENTMEMORY_SECRET}, ${CONFLUENCE_API_TOKEN}) rather than exposed values
- Atlassian server connects to polymicro.atlassian.net; zen server configures multiple LLM API keys with DEBUG logging

## Concepts
- MCP servers
- Model Context Protocol
- Hermes profile configuration
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 4 · Confidence: 1_
