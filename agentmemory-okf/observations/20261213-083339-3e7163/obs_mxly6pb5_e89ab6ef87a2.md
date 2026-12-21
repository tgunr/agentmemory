---
type: Search
title: Search for SSH-isolated serve and owner nonce patterns in hermes_cli
description: Searched pattern isolated.*serve|serve.*isolated|ssh-owner-nonce|ssh_owner_nonce in hermes_cli path
resource: agentmemory://observation/obs_mxly6pb5_e89ab6ef87a2
tags: ["SSH-isolated serve", "ssh_owner_nonce", "hermes serve --isolated", "backend retirement", "search"]
timestamp: 2026-12-13T14:37:16.577373+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 6
confidence: 1
---
# Summary

A file search across the hermes_cli package found 226 matches related to SSH-isolated serve backends and ssh_owner_nonce authentication. The results reveal key architectural components: desktop loopback auth exemption, code-skew retirement watchdogs for isolated SSH backends, and SSH owner nonce application in the web server. This surfaces how isolated desktop backends are authenticated and retired over SSH connections.

## Facts
- Search pattern: isolated.*serve|serve.*isolated|ssh-owner-nonce|ssh_owner_nonce
- Search path: /Users/davec/.hermes/hermes-agent/hermes_cli
- Total matches found: 226
- web_server_boundary.py line 126-144: _desktop_loopback_auth_exempt checks ssh_owner_nonce parameter for Desktop-owned loopback backend auth
- web_server_skew_exit.py: handles code-skew retirement for Desktop-owned hermes serve --isolated backends reached over SSH
- web_server.py line 237: _apply_ssh_owner_nonce function sets global _SSH_OWNER_NONCE
- plugins.py line 189-193: mentions observer hooks isolated by invoke_hook for gateway platform boundary

## Concepts
- SSH-isolated serve
- ssh_owner_nonce
- hermes serve --isolated
- backend retirement

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/plugins.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_boundary.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_skew_exit.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server.py`

_Importance: 6 · Confidence: 1_
