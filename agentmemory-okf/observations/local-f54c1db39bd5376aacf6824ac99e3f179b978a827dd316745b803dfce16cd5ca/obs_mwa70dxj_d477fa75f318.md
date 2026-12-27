---
type: discovery
title: Viewed service-debugging skill content
description: skill_view tool invoked for skill name "service-debugging"
resource: agentmemory://observation/obs_mwa70dxj_d477fa75f318
tags: ["systemd unit debugging", "launchd", "local daemon debugging", "endpoint isolation", "discovery"]
timestamp: 2026-11-10T04:31:21.986887+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 3
confidence: 1
---
# Summary

The agent retrieved the service-debugging skill, which documents how to debug long-running local daemons under launchd/systemd that are running but misbehaving on specific endpoints. The content focuses on unit configuration, namespace/mount view issues, and sandboxing problems rather than application code bugs.

## Facts
- Skill name: service-debugging, version 1.0.0, author: Hermes Agent, license: MIT
- Description: Debug local daemons with selective endpoint failures.
- Tags: debugging, services, daemons, runtime, launchd, systemd, local-server, endpoint-isolation
- Related skill: systematic-debugging; platforms: linux, macos
- Covers Phase 0 troubleshooting for systemd units failing with status=203/EXEC or ExecStartPre exit 1 despite binary working from shell
- Includes guidance on RuntimeDirectory, RequiresMountsFor, shadow/stacked mounts, ProtectHome/ProtectSystem sandboxing, and avoiding inline shell logic in drop-ins

## Concepts
- systemd unit debugging
- launchd
- local daemon debugging
- endpoint isolation

_Importance: 3 · Confidence: 1_
