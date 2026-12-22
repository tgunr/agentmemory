---
type: CommandRun
title: Checked himalaya email client version and inbox list
description: Ran himalaya --version and envelope list on macOS homebrew installation
resource: agentmemory://observation/obs_mxy7gn9c_b00ba6c8dc7c
tags: ["himalaya email client", "Proxmox VE cron jobs", "syncoid ZFS replication", "CLI email management", "commandrun"]
timestamp: 2026-12-22T04:30:11.136968+00:00
source: agentmemory
session_id: local-4fce33aba846ce80634007dac78762b73f3dddf920eefd4b8ed06f463778ca14
importance: 4
confidence: 1
---
# Summary

Executed a terminal command to verify himalaya email client installation and list recent emails from the default account. The client is version 2.1.0 with broad protocol support including IMAP, JMAP, and Gmail. The inbox contains automated Proxmox VE cron job notifications for ZFS replication (syncoid-runner) alongside personal and commercial emails, indicating the account is used for both system administration and personal correspondence.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Listed 25 most recent envelopes from default account including cron emails from root@pve via davec@carltontc.com
- Recent emails include syncoid-runner ZFS replication jobs for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, beta/zips, alpha/www
- Other emails: D-Wave SEC filing, Houston Chronicle newsletter, Amazon order notifications, Aikido Security digest, Prime Video
- Command completed successfully in 2093ms with no errors

## Concepts
- himalaya email client
- Proxmox VE cron jobs
- syncoid ZFS replication
- CLI email management

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
