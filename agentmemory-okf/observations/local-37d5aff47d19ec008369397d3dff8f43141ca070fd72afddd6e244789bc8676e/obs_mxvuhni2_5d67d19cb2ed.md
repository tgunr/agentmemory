---
type: CommandRun
title: Port 8642 identified as local API server port across desktop tests
description: Searched ~/.hermes/hermes-agent for port 8642 and api_server references
resource: agentmemory://observation/obs_mxvuhni2_5d67d19cb2ed
tags: ["port 8642", "local API server", "desktop test suite", "WebSocket connection", "hermes-agent", "commandrun"]
timestamp: 2026-12-20T12:51:30.743818+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes agent codebase for references to port 8642 and api_server configuration. The results reveal port 8642 is the standard local API server port used across the desktop application's test suite, appearing in connection registry, gateway boot, settings, and onboarding tests. Both HTTP base URLs and WebSocket URLs use this port for local mode connections, while remote instances use various hostnames and IPs on the same port.

## Facts
- Port 8642 is referenced in multiple test files under .build/webapp-workspace/apps/desktop/
- Affected files include remote-liveness.test.ts, connection-registry.test.ts, gateway-settings.test.tsx, use-first-run-onboarding.test.tsx, use-gateway-boot-default-plugins.test.tsx, and workspace-session-owner-multiplex.test.ts
- Local mode uses http://127.0.0.1:8642 as baseUrl and ws://127.0.0.1:8642/api/ws for WebSocket connections
- Remote instances reference hostnames spark, mini, loop, tailscale and IPs 100.1.2.3, 192.168.1.5, all on port 8642
- Command also grepped ~/.hermes/config.yaml for api_server but results were truncated in output
- Output was truncated after showing approximately 20 matches

## Concepts
- port 8642
- local API server
- desktop test suite
- WebSocket connection
- hermes-agent

## Files
- `~/.hermes/hermes-agent/.build/webapp-workspace/apps/desktop/electron/remote-liveness.test.ts`
- `~/.hermes/hermes-agent/.build/webapp-workspace/apps/desktop/electron/connection-registry.test.ts`
- `~/.hermes/hermes-agent/.build/webapp-workspace/apps/desktop/src/app/settings/gateway-settings.test.tsx`
- `~/.hermes/hermes-agent/.build/webapp-workspace/apps/desktop/src/app/contrib/hooks/use-first-run-onboarding.test.tsx`
- `~/.hermes/hermes-agent/.build/webapp-workspace/apps/desktop/src/app/gateway/hooks/use-gateway-boot-default-plugins.test.tsx`
- `~/.hermes/hermes-agent/.build/webapp-workspace/apps/desktop/src/app/session/workspace-session-owner-multiplex.test.ts`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
