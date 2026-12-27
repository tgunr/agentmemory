---
type: discovery
title: Viewed reverse-proxy-triage diagnostic skill
description: skill_view returned full playbook for NAT→proxy→backend 503 triage
resource: agentmemory://observation/obs_muuuxxql_06689eb5b18b
tags: ["reverse proxy troubleshooting", "HTTP 503 Service Unavailable", "NAT traversal", "backend health check", "launchd", "systemd", "discovery"]
timestamp: 2026-10-05T06:17:17.321311+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

The agent retrieved the reverse-proxy-triage skill via skill_view, obtaining a complete diagnostic playbook for unreachable subdomains behind reverse proxies. The document teaches layer-by-layer triage from public DNS through NAT and proxy to the backend service, emphasizing that 503s with a valid proxy Server: header point directly at a crashed backend rather than DNS, NAT, or certificate issues.

## Facts
- Skill name: reverse-proxy-triage; description: Diagnose a proxied host 503 tracing NAT→proxy→backend.
- HTTP 503 served by the proxy's Server: header means the proxy is reachable and the upstream backend is down; go straight to backend checks.
- curl 000/timeout/no TLS indicates an earlier break in DNS, router NAT, firewall, or the proxy not listening.
- The playbook provides a 7-step systematic trace: symptom, DNS resolve, router NAT, proxy host listening, backend host listening, backend service manager, and bind/upstream typo checks.
- Backend service recovery differs by OS: macOS uses launchctl bootstrap/kickstart with LaunchAgents plists; Linux uses systemctl is-active/start.
- Pitfalls include venv mismatches between shell probes and plist-named binaries, and loaded jobs that exit nonzero being app faults not launchd problems.

## Concepts
- reverse proxy troubleshooting
- HTTP 503 Service Unavailable
- NAT traversal
- backend health check
- launchd
- systemd

_Importance: 3 · Confidence: 1_
