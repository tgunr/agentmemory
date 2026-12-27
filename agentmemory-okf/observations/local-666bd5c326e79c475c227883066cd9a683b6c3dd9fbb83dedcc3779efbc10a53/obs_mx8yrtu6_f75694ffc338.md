---
type: CommandRun
title: Inspected Nextcloud Music app and PlaylistApiController track references
description: Terminal command in /Volumes/www/nextcloud/apps/music
resource: agentmemory://observation/obs_mx8yrtu6_f75694ffc338
tags: ["Nextcloud Music app", "Playlist API", "PHP controller", "commandrun"]
timestamp: 2026-12-04T12:32:41.934419+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 4
confidence: 1
---
# Summary

The command confirmed the Nextcloud Music app structure and located relevant track-handling references in PlaylistApiController.php. These lines indicate playlist track retrieval and track insertion/removal behavior.

## Facts
- App id is music; name is Music.
- Controller directory includes PlaylistApiController.php among other controllers.
- PlaylistApiController.php references tracks at lines 129, 140, 141, 145, 250, and 262.
- Line 129 sets $result['tracks'] via getTracksFulltree($playlist).
- Lines 140-145 load tracks by ID and inject album data for tracks.

## Concepts
- Nextcloud Music app
- Playlist API
- PHP controller

## Files
- `lib/Controller/PlaylistApiController.php`

_Importance: 4 · Confidence: 1_
