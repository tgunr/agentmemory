---
type: discovery
title: Skill Discovery: service-debugging
description: Overview of service-debugging skill content
resource: agentmemory://observation/obs_mw506ohu_7467ebafd24d
tags: ["service debugging", "systemd", "launchd", "daemon troubleshooting", "runtime mismatch", "endpoint isolation", "discovery"]
timestamp: 2026-11-06T13:21:27.423029+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'service-debugging' skill to understand methodologies for troubleshooting local daemons. This skill provides structured approaches for handling systemd/launchd environment discrepancies and runtime mismatches.

## Facts
- The skill targets debugging long-running local services (daemons) using launchd or systemd.
- Covers scenarios where services are "up" but misbehaving (endpoint failures, ABI errors, environment issues).
- Provides specific troubleshooting for systemd failures like status=203/EXEC and missing runtime directories.
- Emphasizes verifying the actual runtime (Node/Python binary) of a running process versus the interactive shell.

## Concepts
- service debugging
- systemd
- launchd
- daemon troubleshooting
- runtime mismatch
- endpoint isolation

## Files
- `service-debugging`

_Importance: 5 · Confidence: 1_
