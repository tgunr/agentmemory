---
type: CommandRun
title: Verified gateway HERMES_HOME and serve profile config
description: Terminal diagnostic on Hermes gateway process env and MCP server enabled state
resource: agentmemory://observation/obs_mtf9it7m_3ae2d3b49a48
tags: ["environment variables", "MCP server configuration", "Hermes gateway", "profile-based configuration", "commandrun"]
timestamp: 2026-08-30T03:41:24.700780+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A shell command checked the gateway process environment and the active serve configuration. It confirmed HERMES_HOME is set to /Users/davec/.hermes in the gateway process, the desktop serve process uses the "ai" profile rather than default, and both the default profile and root config have agentmemory and context7 MCP servers enabled.

## Facts
- Gateway process environment contains HERMES_HOME=/Users/davec/.hermes
- Desktop serve process is launched with --profile ai
- Default profile (/Users/davec/.hermes/profiles/default/config.yaml) has enabled MCP servers: agentmemory, context7
- Root config (/Users/davec/.hermes/config.yaml) has enabled MCP servers: agentmemory, context7

## Concepts
- environment variables
- MCP server configuration
- Hermes gateway
- profile-based configuration

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
