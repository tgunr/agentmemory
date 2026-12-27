---
type: Search
title: Searched for Hermes web password and secret file locations
description: Multiple filesystem and repository commands were run; some timed out
resource: agentmemory://observation/obs_my1yn2jp_42c3e3c0aa4c
tags: ["Hermes web password", "environment variable configuration", "secret files", "config.yaml", "search"]
timestamp: 2026-12-24T19:34:19.045060+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 5
confidence: 1
---
# Summary

A broad search for references to hermes.polymicro.net and a git history search for HERMES_WEB_PASSWORD both timed out. The investigation found local secret files and confirmed that config.yaml has both an empty password/password_hash pair and a web password value sourced from the HERMES_WEB_PASSWORD environment variable.

## Facts
- Recursive search for "hermes.polymicro.net" timed out after 120 seconds
- /home/davec/.env exists and is 195 bytes
- /home/davec/.secrets is a symlink to .startup/.secrets
- git log search for HERMES_WEB_PASSWORD in hermes_cli/config_defaults.py timed out during repository packing
- git grep in hermes_cli found no direct web.password configuration beyond unrelated web toolset/provider references
- /home/davec/.hermes/config.yaml contains password: '' at line 211 and password_hash at line 212
- /home/davec/.hermes/config.yaml contains password: ${HERMES_WEB_PASSWORD} at line 1249

## Concepts
- Hermes web password
- environment variable configuration
- secret files
- config.yaml

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.env`
- `/home/davec/.secrets`

_Importance: 5 · Confidence: 1_
