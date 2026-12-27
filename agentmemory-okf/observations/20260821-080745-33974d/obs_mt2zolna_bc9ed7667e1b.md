---
type: CommandRun
title: Check git HEAD version of config.yaml mcp_servers state
description: Inspect committed MCP server enable/disable configuration
resource: agentmemory://observation/obs_mt2zolna_bc9ed7667e1b
tags: ["MCP servers configuration", "git show HEAD", "YAML config", "commandrun"]
timestamp: 2026-08-21T13:32:44.560753+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

A terminal command retrieved the committed (HEAD) version of config.yaml and parsed its mcp_servers section with PyYAML. The committed configuration enables 20 of 22 MCP servers, leaving basic-memory and ollama-router disabled. This establishes the baseline committed state for comparison against the working tree.

## Facts
- Git HEAD config.yaml contains 22 MCP servers
- 20 servers enabled: agentmemory, comfyui, desktop-commander, git, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, cloudflare, hugging_face, paypal, stripe
- 2 servers disabled: basic-memory, ollama-router
- Config file located at /Users/davec/.hermes/config.yaml

## Concepts
- MCP servers configuration
- git show HEAD
- YAML config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
