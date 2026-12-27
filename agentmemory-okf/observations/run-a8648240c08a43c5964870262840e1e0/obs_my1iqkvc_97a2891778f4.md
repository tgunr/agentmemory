---
type: CommandRun
title: Searched macOS music-related App Support directories via SSH
description: On host mini.local, listed Group Containers and Application Support entries matching music, itunes, or amp.
resource: agentmemory://observation/obs_my1iqkvc_97a2891778f4
tags: ["SSH command execution", "macOS Application Support", "Group Containers", "music software discovery", "iTunes", "MusicBrainz Picard", "commandrun"]
timestamp: 2026-12-24T12:09:08.904357+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 2
confidence: 1
---
# Summary

A remote SSH command inspected macOS user Library folders for music, iTunes, and amp-related software. It found several iTunes/Music and music-application directories under Application Support, while Group Containers returned no visible matches. This helps identify local media and iTunes-related components on mini.local.

## Facts
- Executed a terminal command over SSH to mini.local that searched ~/Library/Group Containers/ and ~/Library/Application Support/ for entries matching music, itunes, or amp.
- Command completed successfully with exit_code 0 and no error; output showed only the === AppSupport section, so no Group Containers matches were displayed.
- Found under ~/Library/Application Support/: Music, com.apple.iTunesCloud, com.apple.dt.Xcode.ITunesSoftwareService, com.apple.itunes.altool, MuseSampler, org.musicbrainz.Picard, and CampoUIInternal.

## Concepts
- SSH command execution
- macOS Application Support
- Group Containers
- music software discovery
- iTunes
- MusicBrainz Picard

## Files
- `mini.local:~/Library/Group Containers/`
- `mini.local:~/Library/Application Support/`

_Importance: 2 · Confidence: 1_
