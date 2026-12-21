---
type: Observation
title: Service Debugging skill content retrieved
description: skill_view returned service-debugging skill documentation for local daemon troubleshooting
resource: agentmemory://observation/obs_mx90h8ti_cb1cf09de484
tags: ["service debugging", "systemd unit debugging", "launchd", "local daemon troubleshooting", "observation"]
timestamp: 2026-12-04T13:20:27.366667+00:00
source: agentmemory
session_id: local-055bbd7cf9eb875d3d657f2d69a9ce1e06cb55e11f1d881b45bd9d79ce7d96ee
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full service-debugging skill content, which documents how to debug long-running local daemons under launchd/systemd that appear up but misbehave on specific endpoints. It covers diagnosing unit namespace issues, missing runtime directories, mount-dependent paths, and sandboxing problems with ProtectHome/ProtectSystem, emphasizing that unit config faults should be fixed in the unit rather than the application code.

## Facts
- Skill name: service-debugging, version 1.0.0, author Hermes Agent, license MIT
- Description: Debug local daemons with selective endpoint failures
- Tags: debugging, services, daemons, runtime, launchd, systemd, local-server, endpoint-isolation
- Related skill: systematic-debugging
- Platforms: linux, macos
- Covers systemd unit failures (status=203/EXEC), RuntimeDirectory, RequiresMountsFor, ProtectHome/ProtectSystem sandboxing
- Distinguishes application bugs from unit environment/namespace/mount configuration faults

## Concepts
- service debugging
- systemd unit debugging
- launchd
- local daemon troubleshooting

## Files
- `skill:service-debugging`

_Importance: 4 · Confidence: 1_
