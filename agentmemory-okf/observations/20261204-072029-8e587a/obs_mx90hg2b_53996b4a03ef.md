---
type: discovery
title: Skill Discovery: reverse-proxy-triage
description: Viewing troubleshooting methodology for proxied hosts
resource: agentmemory://observation/obs_mx90hg2b_53996b4a03ef
tags: ["reverse proxy triage", "upstream backend", "NAT traversal", "HTTP 503 Service Unavailable", "vhost configuration", "service manager (launchd/systemd)", "discovery"]
timestamp: 2026-12-04T13:20:36.755001+00:00
source: agentmemory
session_id: 20261204_072029_8e587a
importance: 3
confidence: 1
---
# Summary

The user retrieved the 'reverse-proxy-triage' skill, which outlines a structured approach to diagnosing connectivity issues between a reverse proxy and its backend services. This skill is crucial for distinguishing between DNS/NAT failures and backend application crashes.

## Facts
- The skill provides a systematic layer-by-layer triage for 503 errors in NAT/Proxy/Backend chains.
- Key diagnostic: HTTP 503 with a proxy Server header indicates the proxy is up but the upstream backend is down.
- Provides specific commands for Linux (ss, systemctl, iptables) and macOS (lsof, launchctl).
- Warns against conflating Python virtual environments when debugging service managers (launchd/systemd).

## Concepts
- reverse proxy triage
- upstream backend
- NAT traversal
- HTTP 503 Service Unavailable
- vhost configuration
- service manager (launchd/systemd)

_Importance: 3 · Confidence: 1_
