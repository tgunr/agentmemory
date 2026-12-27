---
type: CommandRun
title: Plex Media Server configuration and database inspection
description: Terminal command run to check Plex settings, service status, and SQLite tables
resource: agentmemory://observation/obs_my03aioe_cf47f0be8077
tags: ["Plex Media Server", "systemd service", "SQLite database", "Preferences.xml", "commandrun"]
timestamp: 2026-12-23T12:08:59.150733+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect Plex Media Server configuration and database schema. The Preferences.xml file could not be read due to permission restrictions, but the systemd service status confirmed Plex is running with drop-in overrides. The SQLite library database was successfully queried, revealing multiple settings and play-queue related tables.

## Facts
- Command attempted to grep autoEmptyTrash and FriendlyName from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml but received Permission denied
- plexmediaserver.service is active (running) since Tue 2026-12-22 08:05:24 CST, enabled with drop-in overrides ordering.conf and override.conf
- SQLite database at com.plexapp.plugins.library.db contains tables: view_settings, metadata_item_settings, media_item_settings, media_part_settings, play_queue_items, play_queues, play_queue_generators, media_stream_settings, metadata_item_setting_markers
- Command was flagged for sudo with combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- Plex Media Server
- systemd service
- SQLite database
- Preferences.xml

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/etc/systemd/system/plexmediaserver.service.d/ordering.conf`
- `/etc/systemd/system/plexmediaserver.service.d/override.conf`

_Importance: 5 · Confidence: 1_
