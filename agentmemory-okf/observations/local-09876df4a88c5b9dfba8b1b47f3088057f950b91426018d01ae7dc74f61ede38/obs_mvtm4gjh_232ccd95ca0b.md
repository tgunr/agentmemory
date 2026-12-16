---
type: CommandRun
title: Apply syncoid configuration fix on remote host
description: Executing fix-syncoid-conf.py via SCP and SSH on pve.root
resource: agentmemory://observation/obs_mvtm4gjh_232ccd95ca0b
tags: ["syncoid configuration", "dataset exclusion", "cron job regeneration", "remote configuration management", "commandrun"]
timestamp: 2026-10-29T14:02:21.241609+00:00
source: agentmemory
session_id: local-09876df4a88c5b9dfba8b1b47f3088057f950b91426018d01ae7dc74f61ede38
importance: 6
confidence: 1
---
# Summary

The user remotely executed a Python script to modify the syncoid configuration file on the 'pve' host. The script commented out specific datasets, added a dpool exclusion, and verified the new configuration by regenerating the cron jobs.

## Facts
- Copied fix-syncoid-conf.py to pve.root:/root/fix-syncoid-conf.py
- Successfully commented out 9 blocks: alpha/archive, alpha/debian, alpha/iphoto, alpha/osx, alpha/projects, alpha/root, alpha/save, alpha/windows, beta/data
- Added dpool exclusion: option_exclude_datasets = "dpool/docker"
- Confirmed dpool destination is tank/dpool
- Verified configuration parses by regenerating cron via /usr/local/bin/syncoid-runner

## Concepts
- syncoid configuration
- dataset exclusion
- cron job regeneration
- remote configuration management

## Files
- `/root/syncoid/syncoid.conf`
- `/etc/cron.d/syncoid-jobs`

_Importance: 6 · Confidence: 1_
