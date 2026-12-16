---
type: Error
title: Failed to patch Hermes profile config
description: Attempted to modify security-sensitive configuration file
resource: agentmemory://observation/obs_mtd8g9zb_99d03711af37
tags: ["security restrictions", "configuration management", "Hermes config", "error"]
timestamp: 2026-08-28T17:35:54.501680+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

The agent attempted to update a profile-specific YAML configuration to add a project 'use' command. The operation was rejected by the system because the agent is not permitted to modify security-sensitive Hermes configuration files directly.

## Facts
- Target file: /Users/davec/.hermes/profiles/cc/config.yaml
- Attempted to add 'pu' command to the project-detect configuration
- The system blocked the write operation due to security restrictions
- Error message suggests using 'hermes config' or editing ~/.hermes/config.yaml directly

## Concepts
- security restrictions
- configuration management
- Hermes config

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
