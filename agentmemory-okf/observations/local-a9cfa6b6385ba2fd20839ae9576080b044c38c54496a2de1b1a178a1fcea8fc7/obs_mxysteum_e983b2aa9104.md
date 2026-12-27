---
type: CommandRun
title: Plex Media Server directory listing
description: Inspected /var/lib/plexmediaserver/ and Library subdirectories via terminal
resource: agentmemory://observation/obs_mxysteum_e983b2aa9104
tags: ["Plex Media Server", "SQLite database files", "Linux directory permissions", "commandrun"]
timestamp: 2026-12-22T14:27:58.702718+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command listed Plex Media Server data directories under /var/lib/plexmediaserver/, revealing the Library structure, Preferences.xml, and multiple SQLite database files for the library, blobs, and DLNA components. The operation succeeded, showing directories owned by plex:plex and database backups dated December 2026, confirming Plex Media Server is installed with recent database activity.

## Facts
- Terminal command completed successfully with exit code 0 and no error message
- /var/lib/plexmediaserver/ is owned by plex:plex and contains Library, .cache, and .zshrc
- Library contains Application Support, Cache, Codecs, Crash Reports, Diagnostics, Drivers, Logs, Media, Metadata, Plug-ins, Plug-in Support, Scanners, Setup Plex.html, Updates, and plexmediaserver.pid
- Preferences.xml and Preferences.xml.bak-20261103163300 are present in the Library directory
- SQLite database files include com.plexapp.plugins.library.db and com.plexapp.plugins.library.blobs.db with WAL/SHM sidecars and dated backups from December 2026
- Additional database com.plexapp.dlna.db with WAL/SHM sidecars is also present

## Concepts
- Plex Media Server
- SQLite database files
- Linux directory permissions

## Files
- `/var/lib/plexmediaserver/`
- `/var/lib/plexmediaserver/Library/`
- `/var/lib/plexmediaserver/Library/Preferences.xml`
- `/var/lib/plexmediaserver/Library/com.plexapp.plugins.library.db`
- `/var/lib/plexmediaserver/Library/com.plexapp.plugins.library.blobs.db`
- `/var/lib/plexmediaserver/Library/com.plexapp.dlna.db`

_Importance: 3 · Confidence: 1_
