---
type: CommandRun
title: Remote investigation of panel and design services
description: SSH command to locate panel-related timers, cron jobs, and configurations
resource: agentmemory://observation/obs_mx9hmplh_22af90f0fca3
tags: ["systemd timers", "Apache Alias", "LocationMatch", "remote system investigation", "commandrun"]
timestamp: 2026-12-04T21:20:35.861029+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 5
confidence: 1
---
# Summary

The agent executed a multi-part remote command via SSH to discover how "panel" and "design" components are scheduled and configured. It identified a specific systemd timer and uncovered the Apache routing logic for the panel directories.

## Facts
- A systemd timer `panelrender.timer` is active, scheduled for 16:00:00 CST.
- Apache configuration for `carltoncrafted.com-le-ssl.conf` maps `/panels` to `/beta/design/PanelWebcache` via Alias.
- LocationMatch rules exist for `/panels/source` in the Apache config.
- Target server IP is 10.1.2.1.

## Concepts
- systemd timers
- Apache Alias
- LocationMatch
- remote system investigation

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`

_Importance: 5 · Confidence: 1_
