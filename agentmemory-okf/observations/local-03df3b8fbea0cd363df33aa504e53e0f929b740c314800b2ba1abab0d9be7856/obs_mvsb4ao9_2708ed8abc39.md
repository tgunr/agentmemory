---
type: Observation
title: Update systemd-service-triage skill
description: Patching troubleshooting knowledge for container runtimes and systemd
resource: agentmemory://observation/obs_mvsb4ao9_2708ed8abc39
tags: ["systemd service triage", "cgroup v2 memory swappiness", "podman container errors", "systemd unit failure patterns", "observation"]
timestamp: 2026-10-28T16:06:31.685827+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 4
confidence: 1
---
# Summary

The systemd-service-triage skill was updated to include specific diagnostic patterns for container runtime failures. This helps distinguish between actual timeouts and cgroup v2 configuration errors that cause unit-wide failures.

## Facts
- `podman-restart.service` and `docker compose up` wrappers fail entirely if a single container fails to start.
- A common failure cause is `crun: cannot set memory swappiness with cgroupv2` due to `MemorySwappiness=0` in container specs.
- `podman update` cannot clear certain cgroup v2 errors; requires container recreation/removal.
- Increasing `TimeoutStartSec` is often ineffective as the symptom (`status=125`) mimics a timeout but is actually a runtime error.
- A failed container in a unit ordered before `multi-user.target` delays the host boot completion report.

## Concepts
- systemd service triage
- cgroup v2 memory swappiness
- podman container errors
- systemd unit failure patterns

_Importance: 4 · Confidence: 1_
