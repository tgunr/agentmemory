---
type: Search
title: No syncoid/sanoid systemd units found under /etc/systemd
description: Search for "*syncoid*" or "*sanoid*" in /etc/systemd returned empty
resource: agentmemory://observation/obs_mve0jqvi_b071dfe4b650
tags: ["sanoid", "syncoid", "systemd units", "ZFS snapshot scheduling", "search"]
timestamp: 2026-10-18T16:01:50.282906+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

A filesystem search for systemd unit files related to syncoid or sanoid under /etc/systemd returned no results. This indicates neither sanoid nor syncoid has dedicated systemd units configured on this host, so any scheduling must be handled elsewhere (e.g., cron, timers, or another path).

## Facts
- Command: find /etc/systemd -name "*syncoid*" -o -name "*sanoid*" 2>/dev/null | head -30
- Exit code: 0
- No matching files returned
- Working directory: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- sanoid
- syncoid
- systemd units
- ZFS snapshot scheduling

## Files
- `/etc/systemd`

_Importance: 3 · Confidence: 1_
