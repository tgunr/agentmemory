---
type: discovery
title: Discovery of service-debugging skill
description: Exploring capabilities for debugging local daemons
resource: agentmemory://observation/obs_mxoscta8_0371cc16e05c
tags: ["service debugging", "systemd", "launchd", "daemon debugging", "process namespace", "endpoint isolation", "discovery"]
timestamp: 2026-12-15T14:17:22.496555+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'service-debugging' skill. This skill provides a systematic approach to debugging local services that fail within their service manager (systemd/launchd) environments even when the binaries run correctly in a standard shell.

## Facts
- The 'service-debugging' skill is designed for debugging long-running local services (Node/Python daemons) under launchd or systemd.
- It addresses scenarios where services are "up" but misbehaving (e.g., specific endpoint failures, environment/namespace issues).
- Key debugging techniques include using `systemd-run` to replay commands in fresh transient units and verifying namespaces via `findmnt -T`.
- It identifies specific systemd failure modes like `status=203/EXEC` and missing runtime directories.

## Concepts
- service debugging
- systemd
- launchd
- daemon debugging
- process namespace
- endpoint isolation

_Importance: 5 · Confidence: 1_
