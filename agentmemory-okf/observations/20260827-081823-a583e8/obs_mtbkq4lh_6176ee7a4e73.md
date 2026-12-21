---
type: file_edit
title: Blocked patch to Hermes config.yaml
description: Security policy refused modification of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbkq4lh_6176ee7a4e73
tags: ["Hermes config", "security-sensitive configuration", "configuration provider setting", "file_edit"]
timestamp: 2026-08-27T13:43:57.121005+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

The agent attempted to patch the Hermes configuration file to change the provider setting from agentmemory to builtin, but the tool call was rejected by a security policy that prevents modifying security-sensitive configuration files. The system advised editing ~/.hermes/config.yaml directly or using the hermes config command instead.

## Facts
- Target file: /Users/davec/.hermes/config.yaml
- Attempted change: replace provider value from agentmemory to builtin (replace_all: true)
- Result: Operation refused; security policy prohibits agent modification of Hermes config
- Suggested alternatives: edit ~/.hermes/config.yaml directly or run 'hermes config'

## Concepts
- Hermes config
- security-sensitive configuration
- configuration provider setting

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
