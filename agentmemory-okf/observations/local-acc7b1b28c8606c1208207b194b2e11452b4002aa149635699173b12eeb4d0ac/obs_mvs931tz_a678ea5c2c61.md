---
type: CommandRun
title: Reinstall and test polymicro-path-failover
description: Deployment and validation of network path failover daemon
resource: agentmemory://observation/obs_mvs931tz_a678ea5c2c61
tags: ["network gateway failover", "startup grace period", "route monitoring", "macOS LaunchDaemon", "commandrun"]
timestamp: 2026-10-28T15:09:34.333350+00:00
source: agentmemory
session_id: local-acc7b1b28c8606c1208207b194b2e11452b4002aa149635699173b12eeb4d0ac
importance: 6
confidence: 1
---
# Summary

The user reinstalled the polymicro-path-failover utility and executed a functional test suite. The tests confirmed that the daemon correctly handles startup grace periods without spamming alerts and correctly detects/notifies when routing changes occur outside the watchdog's control.

## Facts
- Binary 'polymicro-path-failover' reinstalled to /usr/local/sbin/ with root ownership.
- Daemon purpose: provides gateway-reachability failover for macOS (Ethernet to Wi-Fi).
- Test A verified grace suppression: route changes during startup grace period do not trigger notifications.
- Test A verified external change alert: manual route changes after grace period trigger notifications.
- Successful failover/failback observed: Ethernet (en0) via 10.1.2.1 and Wi-Fi (en1) via 192.168.88.1.

## Concepts
- network gateway failover
- startup grace period
- route monitoring
- macOS LaunchDaemon

## Files
- `/usr/local/sbin/polymicro-path-failover`
- `notify-grace-test.sh`

_Importance: 6 · Confidence: 1_
