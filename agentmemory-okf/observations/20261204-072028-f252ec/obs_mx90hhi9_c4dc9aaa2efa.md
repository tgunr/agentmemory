---
type: discovery
title: Skill Discovery: service-debugging
description: Detailed documentation for debugging long-running local daemons
resource: agentmemory://observation/obs_mx90hhi9_c4dc9aaa2efa
tags: ["service debugging", "systemd unit configuration", "namespace isolation", "daemon troubleshooting", "launchd", "runtime directory", "discovery"]
timestamp: 2026-12-04T13:20:38.625425+00:00
source: agentmemory
session_id: 20261204_072028_f252ec
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'service-debugging' skill, which provides a systematic methodology for debugging services that are running but misbehaving, particularly when environmental namespaces or service managers (systemd/launchd) are the suspected cause.

## Facts
- The skill 'service-debugging' is designed for troubleshooting long-running local services (Node/Python daemons) under launchd or systemd.
- Key troubleshooting technique: Use `systemd-run --wait --uid=<unit user> <cmd>` to replay commands in a fresh transient unit to isolate environment/namespace issues from application code.
- Common systemd failure modes: Missing runtime directories (use `RuntimeDirectory=`), mount dependencies (use `RequiresMountsFor=`), and namespace/shadow mount issues (detected via `findmnt -T <path>`).
- Identifies '203/EXEC' errors as potential indicators of broken namespace roots rather than simple permission or binary existence issues.

## Concepts
- service debugging
- systemd unit configuration
- namespace isolation
- daemon troubleshooting
- launchd
- runtime directory

_Importance: 5 · Confidence: 1_
