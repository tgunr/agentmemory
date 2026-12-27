---
type: discovery
title: Missing sanoid-syncoid-monitor.sh causing systemd 203/EXEC failures
description: On pve.root, /usr/local/bin script absent; copy exists under /etc/usr/local/bin
resource: agentmemory://observation/obs_mve2dzr8_8cdb5efc144a
tags: ["systemd 203/EXEC", "sanoid syncoid monitoring", "pve.root", "discovery"]
timestamp: 2026-10-18T16:53:21.083754+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 6
confidence: 1
---
# Summary

A systemd service for sanoid/syncoid monitoring failed daily with exit 203/EXEC because the referenced script was absent from /usr/local/bin. The script survived under /etc/usr/local/bin, so the remediation is to copy it into place.

## Facts
- Original script exists at /etc/usr/local/bin/sanoid-syncoid-monitor.sh on pve.root
- Systemd unit /etc/systemd/system/sanoid-syncoid-monitor.service references /usr/local/bin/sanoid-syncoid-monitor.sh
- /usr/local/bin/sanoid-syncoid-monitor.sh was missing, causing daily exit 203/EXEC failures
- Fix: deploy the /etc copy to /usr/local/bin/

## Concepts
- systemd 203/EXEC
- sanoid syncoid monitoring
- pve.root

## Files
- `/etc/usr/local/bin/sanoid-syncoid-monitor.sh`
- `/usr/local/bin/sanoid-syncoid-monitor.sh`
- `/etc/systemd/system/sanoid-syncoid-monitor.service`

_Importance: 6 · Confidence: 1_
