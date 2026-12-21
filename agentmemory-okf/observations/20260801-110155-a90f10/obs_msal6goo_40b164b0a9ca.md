---
type: Error
title: Blocked Hermes config edit attempt
description: Security policy refused automatic modification of ~/.hermes/profiles/ai/config.yaml
resource: agentmemory://observation/obs_msal6goo_40b164b0a9ca
tags: ["Hermes config", "security policy", "LLM provider configuration", "config.yaml", "error"]
timestamp: 2026-08-01T16:29:10.397641+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The agent attempted to patch the Hermes AI configuration to add a llama.cpp provider endpoint, but the operation was blocked by a security policy that prohibits automatic modification of security-sensitive config files. The system instructs editing ~/.hermes/config.yaml directly or using the 'hermes config' CLI instead. This matters because it establishes a boundary on what configuration changes the agent can make autonomously.

## Facts
- Tool: patch attempted to modify /Users/davec/.hermes/profiles/ai/config.yaml
- Change would add llamacpp provider (api: http://127.0.0.1:8081/v1, default_model: llama3.2:3b) alongside existing apple-fm config
- Error: Refusing to write to Hermes config file - security-sensitive configuration
- Instructed to edit ~/.hermes/config.yaml directly or use 'hermes config' instead
- Timestamp: 2026-08-01T16:29:10.397641+00:00

## Concepts
- Hermes config
- security policy
- LLM provider configuration
- config.yaml

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 5 · Confidence: 1_
