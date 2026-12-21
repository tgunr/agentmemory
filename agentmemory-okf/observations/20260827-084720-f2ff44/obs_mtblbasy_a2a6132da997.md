---
type: file_edit
title: Refused edit to Hermes config due to security restrictions
description: Attempted patch to /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtblbasy_a2a6132da997
tags: ["security-sensitive configuration", "Hermes config", "config.yaml", "file_edit"]
timestamp: 2026-08-27T14:00:24.943141+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

The agent attempted to patch the Hermes configuration file by removing the bluebubbles platform entry while keeping telegram disabled. The write was blocked by a security policy that classifies this config as security-sensitive. The user must edit the file directly or use the dedicated hermes config CLI instead.

## Facts
- Tool: patch (mode: replace)
- Target path: /Users/davec/.hermes/config.yaml
- Attempted change: remove bluebubbles platform entry, keep telegram disabled
- Error: Refusing to write to Hermes config file — agent cannot modify security-sensitive configuration
- Suggested alternative: edit ~/.hermes/config.yaml directly or use 'hermes config'

## Concepts
- security-sensitive configuration
- Hermes config
- config.yaml

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
