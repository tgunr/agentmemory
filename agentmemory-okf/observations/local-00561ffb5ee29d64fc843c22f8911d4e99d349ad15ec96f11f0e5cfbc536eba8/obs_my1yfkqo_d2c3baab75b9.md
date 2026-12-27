---
type: CommandRun
title: Inspect session token and dashboard auth source
description: Verified the provisioned token and read the session-token auth provider implementation
resource: agentmemory://observation/obs_my1yfkqo_d2c3baab75b9
tags: ["dashboard auth provider", "session token", "gated mode", "constant-time comparison", "non-interactive auth", "commandrun"]
timestamp: 2026-12-24T19:28:29.376415+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 5
confidence: 1
---
# Summary

The inspection confirmed that a deployment session token is provisioned and examined the provider that exposes it as a first-class dashboard credential. The provider closes the gap for token-only gated deployments by authorizing both REST bearer and WebSocket token credentials without interactive login. Full token material was intentionally redacted.

## Facts
- The session token file exists at /home/davec/.hermes/webapp/session-token
- The token value was read only as a short redacted prefix; the full token was not retained
- plugins/dashboard_auth/session_token/__init__.py defines SessionTokenProvider for gated/non-loopback dashboard mode
- The provider verifies bearer and /api/ws ?token= credentials through verify_session using constant-time comparison
- The provider is non-interactive, registers when a session token is provisioned unless disabled, and can be disabled via dashboard.session_token_auth.enabled: false
- The token is resolved through hermes_cli.web_server_session_token.resolve_session_token, including file: paths
- A second inspection targeted hermes_cli/dashboard_password.py lines 170-200, but its output was truncated

## Concepts
- dashboard auth provider
- session token
- gated mode
- constant-time comparison
- non-interactive auth

## Files
- `/home/davec/.hermes/webapp/session-token`
- `/home/davec/.hermes/hermes-agent/plugins/dashboard_auth/session_token/__init__.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/dashboard_password.py`

_Importance: 5 · Confidence: 1_
