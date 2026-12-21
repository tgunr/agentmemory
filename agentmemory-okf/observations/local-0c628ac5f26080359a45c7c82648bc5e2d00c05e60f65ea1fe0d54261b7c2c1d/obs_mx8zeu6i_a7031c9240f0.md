---
type: CommandRun
title: Listed Hermes gateways and checked active profile
description: Terminal diagnostics for Hermes gateway availability and profile variable
resource: agentmemory://observation/obs_mx8zeu6i_a7031c9240f0
tags: ["Hermes gateway", "process PID", "environment variable", "terminal diagnostics", "commandrun"]
timestamp: 2026-12-04T12:50:35.466536+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 2
confidence: 1
---
# Summary

A terminal diagnostic checked which Hermes gateways are active and what profile is currently selected. All seven gateways are reported under one process PID, while the profile echo produced no output, suggesting HERMES_PROFILE is empty or unset. This helps confirm gateway availability and environment configuration.

## Facts
- The terminal command exited with code 0 and no errors.
- hermes gateway list showed seven gateways: default (current), ai, cc, designer, ollama, systems, and worker.
- All listed gateways reported the same PID, 25990.
- The echo of HERMES_PROFILE printed no value, indicating the profile variable was empty or unset.

## Concepts
- Hermes gateway
- process PID
- environment variable
- terminal diagnostics

_Importance: 2 · Confidence: 1_
