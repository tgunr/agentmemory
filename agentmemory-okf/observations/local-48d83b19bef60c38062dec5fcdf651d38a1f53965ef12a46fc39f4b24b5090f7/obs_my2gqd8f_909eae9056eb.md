---
type: CommandRun
title: SSH DNS resolution failed for syncoid.polymicro.net
description: Cron-triggered terminal command to query ZFS pools via SSH
resource: agentmemory://observation/obs_my2gqd8f_909eae9056eb
tags: ["SSH", "DNS resolution", "ZFS", "cron job", "zpool list", "commandrun"]
timestamp: 2026-12-25T04:00:45.951811+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 4
confidence: 1
---
# Summary

A cron-triggered SSH command attempted to connect to syncoid.polymicro.net to inspect ZFS pool data1, but DNS resolution failed. The hostname could not be resolved, so no ZFS commands ran remotely; the shell pipeline still returned exit 0.

## Facts
- Command attempted: ssh root@syncoid.polymicro.net 'zpool list -H data1; zfs list -H -o name data1'
- Error: ssh: Could not resolve hostname syncoid.polymicro.net: nodename nor servname provided, or not known
- Exit code: 0 (masked by pipe to head and echo)
- Task ID: cron:4146a8cc1cca:3f0603fd1bcf4a16a70b473de1f35e35
- Duration: 206 ms, no tool error

## Concepts
- SSH
- DNS resolution
- ZFS
- cron job
- zpool list

_Importance: 4 · Confidence: 1_
