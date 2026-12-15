---
type: FileRead
title: Read Hermes configuration file
description: Inspecting ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mt4i6vvx_0cdae09c4114
tags: ["configuration management", "autonomous AI agents", "security policy", "command orchestration", "fileread"]
timestamp: 2026-08-22T14:58:36.906530+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

The agent read a portion of the Hermes global configuration file to understand how various autonomous agent skills and security policies are orchestrated via python scripts.

## Facts
- Config defines various skill commands including session-transfer, route, action, am, classify, and optimize.
- Skill paths are located under ~/.hermes/skills/autonomous-ai-agents/ and ~/.hermes/skills/rare/.
- Security settings: redact_secrets is true, allow_private_urls is false, and tirith is enabled.
- Chronos portal URL is https://portal.nousresearch.com.

## Concepts
- configuration management
- autonomous AI agents
- security policy
- command orchestration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
