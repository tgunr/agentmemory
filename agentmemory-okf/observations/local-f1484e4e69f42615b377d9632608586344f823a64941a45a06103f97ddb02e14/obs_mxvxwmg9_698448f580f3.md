---
type: FileRead
title: agentmemory plugin URL validation code inspected
description: ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py lines 92-130
resource: agentmemory://observation/obs_mxvxwmg9_698448f580f3
tags: ["URL validation", "SSRF protection", "loopback host check", "secret placeholder handling", "fileread"]
timestamp: 2026-12-20T14:27:08.070134+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Inspected the agentmemory plugin's URL validation helpers to understand security constraints on base URL configuration. The validation enforces HTTPS for remote servers, restricts HTTP to loopback hosts, and strips placeholder secrets.

## Facts
- File: ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py
- DEFAULT_BASE_URL = "http://localhost:3111", TIMEOUT = 5
- _is_loopback returns True for "localhost" or IP addresses where is_loopback is True
- _validate_url rejects empty/non-string input, whitespace, query (?), fragment (#), invalid ports, missing hostname, @ or backslash in netloc
- _validate_url allows HTTPS any host, or HTTP only on loopback hosts
- _usable_secret trims value and rejects empty or ${...} placeholder secrets
- URL_ERROR message: "Use HTTPS for a remote AgentMemory server or HTTP on loopback. Omit credentials, query and fragment."

## Concepts
- URL validation
- SSRF protection
- loopback host check
- secret placeholder handling

## Files
- `~/.hermes/profiles/develop/plugins/agentmemory/__init__.py`

_Importance: 4 · Confidence: 1_
