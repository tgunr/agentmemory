---
type: file_edit
title: SKILL.md patched with Plex music library notes
description: plex-music-library skill updated via skill_manage
resource: agentmemory://observation/obs_mxyzw6ys_513481a8c474
tags: ["Plex API", "music library metadata", "SKILL.md", "file_edit"]
timestamp: 2026-12-22T17:46:05.764159+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched SKILL.md for the plex-music-library skill, expanding the Notes section with operational details about Plex API quirks including artist unmatching, image upload routes, folder rename behavior, scan timing, and activity title interpretation.

## Facts
- Patched SKILL.md for skill plex-music-library via skill_manage tool (1 operation applied, success=true)
- Added note: DELETE /library/metadata/<id> returns 400 and is not allowed
- Added note: artist name matching can pull wrong cloud artist; use PUT /library/metadata/<artist id>/unmatch (returns 200, guid becomes tv.plex.agents.none://<id>) then upload right image
- Artist image upload: POST /library/metadata/<artist id>/posters with JPEG body and X-Plex-Token header returns 200; /art and /thumb POSTs are not the route
- Album year may be empty despite originallyAvailableAt unless album-level TDRC was read
- Renaming top-level collection folder keeps old Plex rows under Various Artists; move folder out, scan, move back, scan, then unmatch wrong artist
- Whole Music section scan refreshes thousands of albums, takes 30–45 min; wait until /activities is empty before verifying

## Concepts
- Plex API
- music library metadata
- SKILL.md

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
