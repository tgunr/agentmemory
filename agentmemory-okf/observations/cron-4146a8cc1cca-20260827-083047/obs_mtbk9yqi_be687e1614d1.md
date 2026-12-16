---
type: discovery
title: Hermes Environment and Profile Discovery
description: Exploring user home directory and Hermes configurations
resource: agentmemory://observation/obs_mtbk9yqi_be687e1614d1
tags: ["Hermes profiles", "MCP server configuration", "environment variables", "discovery"]
timestamp: 2026-08-27T13:31:23.031284+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_083047
importance: 3
confidence: 1
---
# Summary

The agent performed an environmental audit to identify existing Hermes profiles and configuration files. This establishes the workspace context and identifies where specific MCP server settings are stored.

## Facts
- User home directory is /Users/davec
- Multiple Hermes profiles exist: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Main Hermes configuration is located at /Users/davec/.hermes/config.yaml
- Profile-specific configurations exist in ~/.hermes/profiles/[profile_name]/config.yaml
- No mail-related environment variables (IMAP/SMTP/Gmail) were detected

## Concepts
- Hermes profiles
- MCP server configuration
- environment variables

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`

_Importance: 3 · Confidence: 1_
