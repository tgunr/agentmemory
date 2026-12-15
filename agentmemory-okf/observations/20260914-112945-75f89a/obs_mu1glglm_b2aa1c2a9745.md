---
type: discovery
title: Skill Discovery: hermes-webui
description: Documentation for Hermes WebUI configuration and management
resource: agentmemory://observation/obs_mu1glglm_b2aa1c2a9745
tags: ["PBKDF2 password hashing", "environment variable priority", "network interface binding", "process inspection", "discovery"]
timestamp: 2026-09-14T16:30:21.512209+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'hermes-webui' skill, which provides detailed instructions for managing the Hermes WebUI. This includes methods for password discovery via process inspection, manual hash generation, and network troubleshooting for binding issues.

## Facts
- WebUI runs via server.py on port 8787
- Password priority: HERMES_WEBUI_PASSWORD env var > password_hash in ~/.hermes/webui/settings.json
- If no password is set via env var or settings.json, authentication is disabled
- Default binding for desktop app is 0.0.0.0 (all interfaces)
- Password hashing uses PBKDF2 with a key located at ~/.hermes/webui/.pbkdf2_key

## Concepts
- PBKDF2 password hashing
- environment variable priority
- network interface binding
- process inspection

## Files
- `~/hermes-webui/server.py`
- `~/.hermes/webui/settings.json`
- `~/.hermes/webui/.pbkdf2_key`

_Importance: 5 · Confidence: 1_
