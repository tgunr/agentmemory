---
type: discovery
title: Audit Hermes profiles for Google MCP configurations
description: Scanning profile YAML configs and running processes for Google-related services
resource: agentmemory://observation/obs_mtfthsqo_71e289d96971
tags: ["MCP (Model Context Protocol)", "Gemini models", "profile configuration", "YAML configuration", "discovery"]
timestamp: 2026-08-30T13:00:29.757365+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260830_080002
importance: 4
confidence: 1
---
# Summary

The agent audited Hermes configuration profiles to identify where Google-based Model Context Protocol (MCP) servers and Gemini models are configured. It also checked for active Google-related processes to differentiate between MCP services and desktop applications.

## Facts
- The default profile (/Users/davec/.hermes/profiles/default/config.yaml) contains no Google-related references.
- Multiple other profiles (cc, develop, ollama, personal, ranch, shop, systems) use 'google/gemini-3-flash-preview' and include MCP tools like 'hermes-google_chat', 'google_chat-platform', and 'google_meet'.
- No dedicated MCP processes for Gmail or Google Calendar were found; existing Google processes are related to the Google Drive desktop application.

## Concepts
- MCP (Model Context Protocol)
- Gemini models
- profile configuration
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
