---
type: FileRead
title: Read Hermes configuration file
description: Inspecting /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mrylf14k_f4731de2f137
tags: ["agent configuration", "security policy", "command allowlist", "session management", "YAML configuration", "fileread"]
timestamp: 2026-07-24T07:02:36.375033+00:00
source: agentmemory
session_id: 20260723_164525_968008
importance: 5
confidence: 1
---
# Summary

The user read the primary configuration file for the Hermes agent. This provides visibility into system security policies, integration settings, and available quick commands for session management.

## Facts
- Config includes integration settings for Telegram, Mattermost, and Matrix.
- Approvals are set to manual mode with a 60-second timeout.
- Command allowlist includes sensitive operations like SQL DROP and shell execution.
- Quick commands manage session movement and routing via Python scripts.
- Security features include secret redaction and 'tirith' enablement.
- Code execution is set to 'project' mode with a 300s timeout.

## Concepts
- agent configuration
- security policy
- command allowlist
- session management
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
