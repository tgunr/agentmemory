---
type: CommandRun
title: Himalaya envelope list filtered for Dec 21-22 2026 emails
description: Terminal command via himalaya CLI listing recent email envelopes
resource: agentmemory://observation/obs_mxyaovjh_bc02bbdaf0dd
tags: ["himalaya CLI", "email envelope listing", "cron job", "Proxmox", "syncoid-runner", "command line email filtering", "commandrun"]
timestamp: 2026-12-22T06:00:33.965393+00:00
source: agentmemory
session_id: local-c22cdd1c2665971196f9559983cece6da6e3f21fa13d64f1618de7b4ed3a800b
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email envelopes using the himalaya CLI, filtered to messages from December 21-22, 2026. The output showed a mix of personal correspondence, commercial emails, and automated cron notifications from a Proxmox server running syncoid-runner backup jobs. The command completed successfully in 1813ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60, piped through grep -E "2026-12-2[12]" and awk to print sender, subject, and date fields
- Task ID: cron:4146a8cc1cca:28ba27d02c2d42d9a65be265b4aeccd1; duration 1813ms; status ok, no error
- Output included emails from Harbor Freight, D-Wave SEC filing, Houston Chronicle, Amazon.com, FedEx Delivery Manager, Prime Video, and Proxmox cron syncoid-runner jobs for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, beta/zips, alpha/www, beta/3cl
- Cron notifications ran as root@pve from davec@carltontc.com on 2026-12-21

## Concepts
- himalaya CLI
- email envelope listing
- cron job
- Proxmox
- syncoid-runner
- command line email filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
