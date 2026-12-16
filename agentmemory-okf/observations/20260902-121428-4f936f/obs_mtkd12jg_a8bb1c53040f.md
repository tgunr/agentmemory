---
type: Error
title: Failed to patch Hermes configuration
description: Attempted to update optimize and apply commands in config.yaml
resource: agentmemory://observation/obs_mtkd12jg_a8bb1c53040f
tags: ["security-sensitive configuration", "permission error", "Hermes config", "error"]
timestamp: 2026-09-02T17:18:26.328020+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 5
confidence: 1
---
# Summary

The agent tried to expand the configuration of the 'optimize' skill by adding new execution commands. The operation failed because the agent is prohibited from modifying the core Hermes configuration file directly for security reasons.

## Facts
- The agent attempted to add 'apply' and 'apply-show' commands to the 'optimize' workflow in config.yaml.
- The modification was rejected by the system's security policy.
- The error message specifies that /Users/davec/.hermes/config.yaml is a security-sensitive file.
- Manual edits or the 'hermes config' command are required for this file.

## Concepts
- security-sensitive configuration
- permission error
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
