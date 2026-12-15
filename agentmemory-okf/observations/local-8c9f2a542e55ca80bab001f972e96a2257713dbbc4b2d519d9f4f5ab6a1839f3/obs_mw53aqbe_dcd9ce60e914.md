---
type: CommandRun
title: Remote reconnaissance of Nextcloud directory and configuration
description: Executing SSH commands to locate Backblaze/B2 configuration files
resource: agentmemory://observation/obs_mw53aqbe_dcd9ce60e914
tags: ["Nextcloud configuration", "Backblaze B2", "Remote reconnaissance", "systemd service scanning", "commandrun"]
timestamp: 2026-11-06T14:48:35.255565+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

The command attempted to scan the Nextcloud installation for any traces of Backblaze B2 integration in both user configuration files and system-level service/cron definitions. The search returned no matches for the specified keywords, suggesting integration might be configured differently or uses different naming conventions.

## Facts
- Target host: 10.1.2.1
- List of directories in /home/nextcloud includes appdata_e18b439082f9e, appdata_ocm6idu29tg8, appdata_ocoxccxb8qnv, and files_external
- No direct matches for Backblaze or B2 patterns were found in /home/nextcloud/config or systemd/cron services via the initial grep

## Concepts
- Nextcloud configuration
- Backblaze B2
- Remote reconnaissance
- systemd service scanning

## Files
- `/home/nextcloud`
- `/home/nextcloud/config`
- `/etc/systemd/system/*.service`
- `/etc/cron*/`

_Importance: 4 · Confidence: 1_
