---
type: CommandRun
title: Verify agentmemory_observer plugin status
description: Checking Hermes plugin configuration for designer and worker profiles
resource: agentmemory://observation/obs_muuryrey_38388cbd681d
tags: ["plugin architecture", "agent observation", "Hermes profiles", "REST API integration", "commandrun"]
timestamp: 2026-10-05T04:53:56.933314+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The command checked the status of the agentmemory_observer plugin across different Hermes profiles. It confirmed that the designer profile is correctly configured to observe tool calls, while the worker profile currently has the plugin disabled.

## Facts
- The agentmemory_observer plugin version is 1.0.0
- The plugin is 'enabled' for the 'designer' profile
- The plugin is 'not enabled' for the 'worker' profile
- The plugin functions by sending tool call observations to a local AgentMemory REST API

## Concepts
- plugin architecture
- agent observation
- Hermes profiles
- REST API integration

_Importance: 5 · Confidence: 1_
