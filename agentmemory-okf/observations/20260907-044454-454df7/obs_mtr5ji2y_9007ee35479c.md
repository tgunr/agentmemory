---
type: CommandRun
title: Deploy index.html and restart apple-music-add-all service
description: check2.js still flags 7 root-absolute api/token refs before deploy
resource: agentmemory://observation/obs_mtr5ji2y_9007ee35479c
tags: ["deployment", "systemd user service", "root-absolute API paths", "commandrun"]
timestamp: 2026-09-07T11:23:12.580288+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 6
confidence: 1
---
# Summary

Deployed the updated index.html to the remote host and restarted the apple-music-add-all user service, which came back active. The pre-deploy check still reports 7 root-absolute api/token references remaining, so the frontend likely still uses absolute paths that may break under a subpath.

## Facts
- node /tmp/apple-all-deploy/check2.js reported 7 remaining root-absolute api/token references: '/token and multiple /api/ refs
- scp -q copied /tmp/apple-all-deploy/index.html to davec@10.1.2.1:~/apple-music-add-all/
- ssh restarted apple-music-add-all.service (user unit) and waited 1 second
- systemctl --user is-active returned "active"
- Overall command exit code 0; command auto-approved after security scan flagged raw IP and service restart

## Concepts
- deployment
- systemd user service
- root-absolute API paths

## Files
- `/tmp/apple-all-deploy/index.html`
- `/tmp/apple-all-deploy/check2.js`

_Importance: 6 · Confidence: 1_
