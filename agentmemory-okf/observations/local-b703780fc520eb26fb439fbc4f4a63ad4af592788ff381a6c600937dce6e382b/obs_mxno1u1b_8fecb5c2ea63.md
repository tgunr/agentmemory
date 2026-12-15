---
type: discovery
title: System Capabilities Discovery
description: Querying available tool integrations and system permissions
resource: agentmemory://observation/obs_mxno1u1b_8fecb5c2ea63
tags: ["capability discovery", "MCP integration", "tool registration", "environment configuration", "discovery"]
timestamp: 2026-12-14T19:29:05.615558+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

The agent performed a capability discovery to identify available tools and integration statuses. It identified several active integrations (email, calendar, messaging) and noted specific missing environment variables for remote browser functionality.

## Facts
- Available capabilities: portable_files, calendar, email, browser, messaging, automation
- Unverified capabilities: kanban (Hermes Kanban), secure_access (browser_vault)
- Needs-setup: remote_browser (requires BROWSERBASE_API_KEY and BROWSERBASE_PROJECT_ID)
- Capabilities include MCP integrations for Apple Calendar, Mail, and Messages

## Concepts
- capability discovery
- MCP integration
- tool registration
- environment configuration

_Importance: 5 · Confidence: 1_
