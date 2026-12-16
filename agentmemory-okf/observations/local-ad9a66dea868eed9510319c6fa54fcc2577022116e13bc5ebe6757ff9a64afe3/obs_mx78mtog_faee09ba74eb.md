---
type: Error
title: Permission Denied: Hermes Config Modification
description: Attempted to patch provider configurations in ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mx78mtog_faee09ba74eb
tags: ["security-sensitive configuration", "CLI configuration management", "Hermes config", "error"]
timestamp: 2026-12-03T07:33:12.256336+00:00
source: agentmemory
session_id: local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3
importance: 5
confidence: 1
---
# Summary

The agent tried to update the AI provider list in the Hermes configuration to include SubQ. The operation failed because the agent is prohibited from modifying security-sensitive configuration files via standard file-writing tools.

## Facts
- The agent attempted to use the 'patch' tool to add 'subq' provider configuration to the Hermes config file.
- The system blocked the write operation due to security restrictions on sensitive configuration files.
- The error message suggests using 'hermes config' command or direct manual editing instead.
- Target file: /Users/davec/.hermes/config.yaml

## Concepts
- security-sensitive configuration
- CLI configuration management
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
