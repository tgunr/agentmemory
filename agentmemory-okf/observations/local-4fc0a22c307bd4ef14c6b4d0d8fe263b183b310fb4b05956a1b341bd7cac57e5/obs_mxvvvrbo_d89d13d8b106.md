---
type: CommandRun
title: List emails via himalaya CLI with filtering
description: himalaya envelope list piped through awk and grep to show non-newsletter mail
resource: agentmemory://observation/obs_mxvvvrbo_d89d13d8b106
tags: ["himalaya email CLI", "ZFS syncoid replication", "Proxmox cron jobs", "command pipeline filtering", "commandrun"]
timestamp: 2026-12-20T13:30:28.495293+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list envelopes from the default account, then parsed and filtered the output to surface non-newsletter messages. The results show a mix of home-server administration traffic (cron-driven ZFS syncoid replication on a Proxmox node) and personal emails, revealing the user's infrastructure and email habits.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60, output formatted with awk splitting on ┆ delimiter into DATE | FROM | SUBJECT
- Grep filter excluded newsletters and senders matching kickstarter, tangle, medium, chronicle, internxt, harvey, amazon, quora, substack, nytimes, linkedin, reddit, indeed, github, vercel, cloudflare, noreply, digest, newsletter
- head -40 limited output; timestamps range 2026-12-19 to 2026-12-20 with offsets -06:00, +00:00, -05:00, -08:00
- Many cron emails from davec@carltontc.com regarding syncoid-runner --cleanup on ZFS datasets (alpha/, beta/, rpool/ROOT/pve-1, dpool, etc.) on a Proxmox (pve) host
- System emails from root: Sanoid/Syncoid Monitoring Warnings and Critical Issues
- Personal/consumer emails from Apple, Ollama, Find My, Harbor Freight, Rockler, GoDaddy Renewals, and others

## Concepts
- himalaya email CLI
- ZFS syncoid replication
- Proxmox cron jobs
- command pipeline filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
