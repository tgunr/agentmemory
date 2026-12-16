---
type: file_write
title: Create installation shell script
description: Generating a bash script to deploy panelrender components
resource: agentmemory://observation/obs_mx90pqa8_57c84dac68c2
tags: ["bash deployment script", "systemd service", "systemd timer", "file migration", "file_write"]
timestamp: 2026-12-04T13:27:03.248612+00:00
source: agentmemory
session_id: 20261204_072416_cf42d2
importance: 5
confidence: 1
---
# Summary

A bash installation script was written to /Users/davec/.hermes/cache/scratch/install_panels.sh. This script automates the deployment of the panelrender service, including file backups, permission settings, and systemd unit activation.

## Facts
- Script creates a backup of /opt/panelrender/render_panels.py
- Deploys new python script and systemd service/timer files
- Handles migration of /beta/design/PanelWebcache/source to /opt/panelrender/old-staged-source
- Reloads systemd daemon and enables panelrender.timer

## Concepts
- bash deployment script
- systemd service
- systemd timer
- file migration

## Files
- `/Users/davec/.hermes/cache/scratch/install_panels.sh`

_Importance: 5 · Confidence: 1_
