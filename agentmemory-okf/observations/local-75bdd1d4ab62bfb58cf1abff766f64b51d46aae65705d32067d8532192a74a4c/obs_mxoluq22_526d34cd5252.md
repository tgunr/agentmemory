---
type: discovery
title: Skill Discovery: service-debugging
description: Retrieved details for the service-debugging skill
resource: agentmemory://observation/obs_mxoluq22_526d34cd5252
tags: ["systemd debugging", "daemon troubleshooting", "namespace isolation", "launchd", "endpoint isolation", "systematic debugging", "discovery"]
timestamp: 2026-12-15T11:15:20.810429+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 5
confidence: 1
---
# Summary

The agent queried the skill library and discovered the 'service-debugging' skill. This skill provides a systematic methodology for diagnosing local daemon failures related to systemd/launchd configurations, namespaces, and mount points rather than just application code.

## Facts
- The skill 'service-debugging' is designed for debugging long-running local daemons (Node/Python) under launchd or systemd.
- Key troubleshooting strategy involves using `systemd-run` to replicate the unit's environment and namespace.
- Identifies specific causes for service failures like missing RuntimeDirectory, missing mount dependencies (RequiresMountsFor), and namespace/shadow mount issues (203/EXEC errors).
- Provides guidance on debugging environment-specific failures where a command works in a shell but fails within a systemd/launchd unit.

## Concepts
- systemd debugging
- daemon troubleshooting
- namespace isolation
- launchd
- endpoint isolation
- systematic debugging

_Importance: 5 · Confidence: 1_
