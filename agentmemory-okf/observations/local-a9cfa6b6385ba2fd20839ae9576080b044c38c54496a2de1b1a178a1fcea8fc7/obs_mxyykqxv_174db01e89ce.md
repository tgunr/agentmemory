---
type: file_edit
title: Patched plex-music-library skill with When to Use section
description: skill_manage tool inserted documentation before root causes section
resource: agentmemory://observation/obs_mxyykqxv_174db01e89ce
tags: ["Plex music library", "MP3 tagging", "skill patch", "Plexメタデータ修正", "file_edit"]
timestamp: 2026-12-22T17:09:12.163171+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

The skill_manage tool applied a documentation patch to the plex-music-library skill, adding a "When to Use" section that describes scenarios for fixing Plex music metadata issues such as incorrect artist, album, title, or cover art, songs lumped under "Various Artists" or "Unknown Album", and MP3 tagging needs. The content was inserted ahead of the existing "two root causes" section and the operation completed successfully with no errors.

## Facts
- Tool: skill_manage, action: patch, skill name: plex-music-library
- Inserted "## When to Use" section before existing "## The two root causes (check both before touching anything)" heading
- New content covers Plex server on pve, section 6 "Music", wrong artist/album/title/cover art, Various Artists, Unknown Album, and MP3 tagging for correct Plex display
- Result: success=true, operations_applied=1, duration_ms=568, is_error=false

## Concepts
- Plex music library
- MP3 tagging
- skill patch
- Plexメタデータ修正

## Files
- `plex-music-library`

_Importance: 4 · Confidence: 1_
