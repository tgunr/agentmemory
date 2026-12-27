---
type: Error
title: Blocked patch to Hermes config.yaml
description: Agent refused to modify security-sensitive config file
resource: agentmemory://observation/obs_muqo6okl_ca59bb3c6597
tags: ["config security policy", "Hermes configuration", "dispatch settings", "error"]
timestamp: 2026-10-02T07:57:03.331740+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

The agent attempted to update Hermes dispatch configuration (default_assignee and failure_limit) in config.yaml, but the patch was refused because the file is security-sensitive. The user must apply these changes manually or via the 'hermes config' command.

## Facts
- Attempted patch on /Users/davec/.hermes/config.yaml
- Requested change: default_assignee from "" to "worker"
- Requested change: failure_limit from 1 to 3
- Tool error: Refusing to write to Hermes config file; agent cannot modify security-sensitive configuration
- Suggested alternatives: edit ~/.hermes/config.yaml directly or use 'hermes config'

## Concepts
- config security policy
- Hermes configuration
- dispatch settings

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
