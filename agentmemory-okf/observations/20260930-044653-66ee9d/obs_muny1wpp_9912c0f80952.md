---
type: Error
title: Attempted to patch Hermes config context lengths
description: Patch refused - security-sensitive config file
resource: agentmemory://observation/obs_muny1wpp_9912c0f80952
tags: ["Hermes config", "context length", "security-sensitive config", "error"]
timestamp: 2026-09-30T10:09:58.234372+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

Agent attempted to update kilo-auto model context lengths in Hermes config but was blocked by security policy. User must edit ~/.hermes/config.yaml directly or use the hermes config CLI.

## Facts
- Patch targeted /Users/davec/.hermes/config.yaml
- Attempted to change kilo-auto/free context_length from 65536 to 256000
- Attempted to change kilo-auto/efficient context_length from 65536 to 1000000
- Attempted to change kilo-auto/balanced context_length from 65536 to 1000000
- Refused: agent cannot modify security-sensitive configuration
- Suggested editing directly or using 'hermes config' instead

## Concepts
- Hermes config
- context length
- security-sensitive config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
