---
type: CommandRun
title: Inspect Plex, Suricata-update systemd units and media mounts on pve
description: Read-only systemctl cat/list-units over SSH to pve as root
resource: agentmemory://observation/obs_mvsavqqj_3f7afc4c727a
tags: ["systemd unit drop-in override", "systemctl cat", "Plex Media Server tuning", "CPU affinity and I/O scheduling", "Suricata rule updates", "systemd mount units", "SSH remote administration", "commandrun"]
timestamp: 2026-10-28T15:59:52.599440+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 5
confidence: 1
---
# Summary

Enumerated the full systemd unit definitions for Plex Media Server and the Suricata rules updater on the pve host, plus the alpha-media mount units. The Plex service is heavily tuned via a drop-in override (8G memory cap, 65536 FDs, CPU affinity on cores 28-55, tank-pool transcoding TMPDIR), which is key context for any performance or resource troubleshooting. Suricata updates run as root every activation, separate from the suricata.service itself.

## Facts
- plexmediaserver.service ships from /lib/systemd/system/plexmediaserver.service; runs as User=plex Group=plex, Type=simple, Restart=on-failure, RestartSec=5, StartLimitInterval=60s, StartLimitBurst=3, WantedBy=multi-user.target, After=network.target network-online.target
- Plex unit sets PLEX_MEDIA_SERVER_APPLICATION_SUPPORT_DIR=/var/lib/plexmediaserver/Library/Application Support, PLEX_MEDIA_SERVER_HOME=/usr/lib/plexmediaserver, PLEX_MEDIA_SERVER_MAX_PLUGIN_PROCS=6 (overridden), logs to journal with SyslogIdentifier=Plex Media Server
- ExecStartPre creates the application support dir if missing; ExecStart exports vendor/model/platform info from /etc/os-release and uname -m before exec'ing Plex Media Server
- Override at /etc/systemd/system/plexmediaserver.service.d/override.conf: TMPDIR=/tank/plex-transcoding (faster temp dir on mirrored tank pool)
- Override sets PLEX_MEDIA_SERVER_MAX_PLUGIN_PROCS=12, LimitNOFILE=65536, LimitNPROC=8192, MemoryAccounting=yes, MemoryMax=8G
- Override pins CPU affinity to cores 28-55 (second socket, avoiding first socket busy with system), IOSchedulingClass=1, IOSchedulingPriority=4, and PLEX_MEDIA_SERVER_USE_SYSLOG=false
- suricata-update.service: Description="Update Suricata Rules", After=network.target, Wants=suricata.service, Type=simple, User=root, WorkingDirectory=/usr/sbin, ExecStart=/usr/sbin/suricata-oinkmaster-updater, Restart=on-failure, SuccessExitStatus=0, WantedBy=multi-user.target
- Media mount units present: alpha-media-audiobooks, books, downloads, homevideo, itunes, movies, music, photoprism (.mount)

## Concepts
- systemd unit drop-in override
- systemctl cat
- Plex Media Server tuning
- CPU affinity and I/O scheduling
- Suricata rule updates
- systemd mount units
- SSH remote administration

## Files
- `/lib/systemd/system/plexmediaserver.service`
- `/etc/systemd/system/plexmediaserver.service.d/override.conf`
- `/lib/systemd/system/suricata-update.service`
- `/usr/sbin/suricata-oinkmaster-updater`
- `/tank/plex-transcoding`
- `/var/lib/plexmediaserver/Library/Application Support`

_Importance: 5 · Confidence: 1_
