---
type: Search
title: Search Hermes config for web/auth settings
description: Inspected config.yaml web/auth sections; .env access blocked by credential protection
resource: agentmemory://observation/obs_my1y4pbs_0a484cbed695
tags: ["Hermes config", "basic auth", "credential store protection", "environment variable interpolation", "search"]
timestamp: 2026-12-24T19:20:02.104113+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Ran a combined search over config.yaml and .env for web/auth/username/password/token settings. The config.yaml search succeeded and revealed basic_auth (admin username, empty password, redacted hash), a web block referencing ${HERMES_WEB_PASSWORD}, and a webapp block pointing at https://hermes.polymicro.net. The .env search was blocked by Hermes credential-store protection, so env-backed secrets were not exposed.

## Facts
- config.yaml basic_auth block (around lines 210-219): password is empty string '', password_hash is a redacted secret, username is 'admin', public_url is ''
- config.yaml has a web block (line 1246) with password sourced from ${HERMES_WEB_PASSWORD} (line 1249)
- config.yaml has a webapp block (line 1265) with public_url "https://hermes.polymicro.net" (line 1269)
- search_files on /home/davec/.hermes/.env was denied: Hermes credential store cannot be read directly (defense-in-depth)

## Concepts
- Hermes config
- basic auth
- credential store protection
- environment variable interpolation

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/.env`

_Importance: 4 · Confidence: 1_
