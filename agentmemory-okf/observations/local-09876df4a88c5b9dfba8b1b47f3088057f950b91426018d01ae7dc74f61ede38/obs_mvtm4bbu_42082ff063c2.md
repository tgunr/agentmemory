---
type: file_write
title: Create syncoid configuration repair script
description: Automation script to fix syncoid.conf based on missing ZFS datasets
resource: agentmemory://observation/obs_mvtm4bbu_42082ff063c2
tags: ["ZFS dataset management", "Configuration automation", "Python automation", "syncoid", "file_write"]
timestamp: 2026-10-29T14:02:14.487296+00:00
source: agentmemory
session_id: local-09876df4a88c5b9dfba8b1b47f3088057f950b91426018d01ae7dc74f61ede38
importance: 6
confidence: 1
---
# Summary

A Python script was created to automate the cleanup of syncoid configuration. It comments out sections for non-existent ZFS datasets and excludes the docker dataset from recursive replication to prevent cron job errors.

## Facts
- Target config file: /root/syncoid/syncoid.conf
- Disables blocks for missing datasets: alpha/archive, alpha/debian, alpha/iphoto, alpha/osx, alpha/projects, alpha/root, alpha/save, alpha/windows, beta/data
- Adds 'option_exclude_datasets = "dpool/docker"' to the [dpool] recursive job
- Creates a timestamped backup of the original config before modification

## Concepts
- ZFS dataset management
- Configuration automation
- Python automation
- syncoid

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/fix-syncoid-conf.py`

_Importance: 6 · Confidence: 1_
