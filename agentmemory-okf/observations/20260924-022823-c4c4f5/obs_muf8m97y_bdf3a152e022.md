---
type: CommandRun
title: DNS and HTTP redirect verification via ttl-wait-verify.sh
description: bash /tmp/ttl-wait-verify.sh completed with exit code 0
resource: agentmemory://observation/obs_muf8m97y_bdf3a152e022
tags: ["DNS verification", "HTTP redirect testing", "status code validation", "commandrun"]
timestamp: 2026-09-24T07:55:48.140220+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 4
confidence: 1
---
# Summary

The verification script confirmed DNS propagation for polymicro.net to IP 98.96.55.218 across public resolvers (1.1.1.1, 8.8.8.8) and LAN, and validated redirect behavior with HTTPS returning 302 and HTTP returning 301 status codes. All checks passed successfully with exit code 0.

## Facts
- Executed: bash /tmp/ttl-wait-verify.sh with 420 second timeout
- DNS resolution: polymicro.net. resolves to 98.96.55.218 via 1.1.1.1, 8.8.8.8, and LAN resolvers
- HTTPS requests (x5): all returned 302 status codes
- HTTP requests (x3): all returned 301 status codes as expected
- Exit code: 0, no errors reported

## Concepts
- DNS verification
- HTTP redirect testing
- status code validation

## Files
- `/tmp/ttl-wait-verify.sh`

_Importance: 4 · Confidence: 1_
