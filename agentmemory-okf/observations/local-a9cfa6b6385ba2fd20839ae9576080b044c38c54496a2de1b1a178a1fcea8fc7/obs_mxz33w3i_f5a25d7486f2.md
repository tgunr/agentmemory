---
type: CommandRun
title: Plex music library diagnostic (diag4.sh)
description: Checked activities, logs, artist/track mismatches, and library_sections settings
resource: agentmemory://observation/obs_mxz33w3i_f5a25d7486f2
tags: ["Plex Media Server", "music library metadata", "artist track count mismatch", "commandrun"]
timestamp: 2026-12-22T19:16:03.774100+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic script against the Plex Media Server database/environment. It found no active activities, several large rotated logs, and significant artist/track count mismatches (notably Three Dog Night with 1601 vs 6369). The music library section is configured with the Plex Music agent/scanner and has an empty query_xml. These mismatches suggest metadata corruption or duplicate artist entries needing further investigation.

## Facts
- activities table returned no rows
- Five rotated Plex Media Server logs exist (~10MB each) plus current log (~3MB)
- "Three Dog Night" appears 0 times in the main Plex log
- Artist track-count mismatches include Three Dog Night (1601 | 6369), The Beatles (24931 | 719), John Lennon (30433 | 493), Glen Campbell (15367 | 466), Fleetwood Mac (24441 | 446), Frank Sinatra (17137 | 393), U2 (8121 | 327), Chet Atkins (34607 | 309)
- library_sections uses agent tv.plex.agents.music and scanner "Plex Music"
- library_sections query_xml is empty
- Tables containing "setting": media_item_settings, media_part_settings, media_stream_settings, metadata_item_setting_markers, metadata_item_settings, plugin_prefixes, preferences, view_settings

## Concepts
- Plex Media Server
- music library metadata
- artist track count mismatch

## Files
- `/tmp/diag4.sh`

_Importance: 5 · Confidence: 1_
