---
type: CommandRun
title: Sanoid monitoring reports critical missing snapshots on dpool
description: SSH health check to pve.root found dpool/docker and many dpool/podman datasets lacking daily and monthly snapshots
resource: agentmemory://observation/obs_mvcyeg09_9026d51898fa
tags: ["Sanoid", "ZFS snapshot monitoring", "snapshot retention", "podman storage", "SSH command execution", "critical alerts", "commandrun"]
timestamp: 2026-10-17T22:13:57.507206+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 7
confidence: 1
---
# Summary

A remote Sanoid snapshot health check on pve.root produced multiple CRITICAL alerts for missing daily and monthly snapshots. The visible results cover dpool/docker, dpool/podman, and numerous podman hash-named subdirectories, with output cut off by the command and tool capture. This points to a likely snapshot scheduling, configuration, or retention problem that needs investigation.

## Facts
- Ran over SSH to pve.root from /Users/davec/.hermes/profiles/systems/workspace/pveroot: /usr/sbin/sanoid --monitor-snapshots --quiet 2>&1 | head -40; echo "EXIT=$?"
- Sanoid output starts with CRIT alerts that dpool/docker has no daily snapshots at all and no monthly snapshots at all.
- Sanoid also reports CRIT alerts that dpool/podman has no daily snapshots at all and no monthly snapshots at all.
- Many CRIT entries name dpool/podman/ followed by a 64-character hexadecimal directory, each stating it has no daily snapshots at all and no monthly snapshots at all.
- The captured output is truncated, so the full alert count and the echoed EXIT status are not visible.

## Concepts
- Sanoid
- ZFS snapshot monitoring
- snapshot retention
- podman storage
- SSH command execution
- critical alerts

## Files
- `/usr/sbin/sanoid`
- `dpool/docker`
- `dpool/podman`

_Importance: 7 · Confidence: 1_
