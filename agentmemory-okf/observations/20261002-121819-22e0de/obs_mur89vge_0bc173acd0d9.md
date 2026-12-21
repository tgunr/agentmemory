---
type: CommandRun
title: Worker MCP server configuration inspected
description: Reading config.yaml, .env, and SOUL.md from hermes worker profile
resource: agentmemory://observation/obs_mur89vge_0bc173acd0d9
tags: ["MCP server configuration", "Hermes profile", "環境変数置換", "Model Context Protocol", "commandrun"]
timestamp: 2026-10-02T17:19:24.539166+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 5
confidence: 1
---
# Summary

The agent inspected the Hermes worker profile by reading config.yaml, .env, and SOUL.md. The config.yaml reveals an extensive MCP server registry with 20+ servers, most enabled, connecting to local and remote services including Atlassian, Redmine, Zen, Ollama, and community MCP servers. Disabled servers include comfyui and several OAuth-based services (cloudflare, hugging_face, paypal, stripe). Credentials use environment variable placeholders rather than hardcoded values.

## Facts
- Command read three worker profile files: /Users/davec/.hermes/profiles/worker/config.yaml, .env, and SOUL.md
- config.yaml defines 20+ MCP servers with commands, args, env vars, and enabled status
- Enabled servers include agentmemory, desktop-commander, git, basic-memory, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, ollama-router, and Homebrew
- Disabled servers include comfyui, cloudflare, hugging_face, paypal, and stripe
- MCP servers use various runners: npx, uvx, bunx, python venvs, and direct binaries
- Credentials are referenced via ${VAR} syntax (e.g., AGENTMEMORY_SECRET, BRAVE_API_KEY, CONFLUENCE_API_TOKEN, REDMINE_API_KEY)
- Local services referenced: pve.local:3000 (redmine), pve.local:4000 (docmost), localhost:3111 (agentmemory), localhost:11434 (ollama)
- Output was truncated after the Homebrew server entry

## Concepts
- MCP server configuration
- Hermes profile
- 環境変数置換
- Model Context Protocol

## Files
- `/Users/davec/.hermes/profiles/worker/config.yaml`
- `/Users/davec/.hermes/profiles/worker/.env`
- `/Users/davec/.hermes/profiles/worker/SOUL.md`

_Importance: 5 · Confidence: 1_
