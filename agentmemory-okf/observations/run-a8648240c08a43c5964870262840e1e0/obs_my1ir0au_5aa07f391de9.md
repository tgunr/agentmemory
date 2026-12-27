---
type: CommandRun
title: Remote Music log grep found AMP assertion failures
description: SSH grep of /tmp/music_log_all.txt on mini.local for 05:11:57 assertions
resource: agentmemory://observation/obs_my1ir0au_5aa07f391de9
tags: ["Apple Music logging", "AMP Core assertions", "assertion failure", "err -54", "downloadFileSpecIsValid", "SSH log grep", "commandrun"]
timestamp: 2026-12-24T12:09:28.902243+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A remote log grep on mini.local surfaced repeated Apple Music/AMP Core assertion failures at 05:11:57, mostly err == (-54) plus a downloadFileSpecIsValid validity assertion. This suggests a possible music download or media service error, though the command itself succeeded and only captured grep matches.

## Facts
- Executed an SSH command to mini.local grepping /tmp/music_log_all.txt for lines at 05:11:57 matching amp.core, amp.MediaServices, ampp, AMP, Library, JetEngine, or download.
- Filtered out SiriRepresentation, MPCExternalPlayback, MusicKit:Model, storeservices, iTunesCloud, and powermanagement, then showed the first 40 matches.
- Output contained six log lines at 2026-12-24 05:11:57.750 E from Music[34799:2148c97] under com.apple.amp.core:assertions.
- Lines included four Assertion failure: err == (-54), one Assertion failure: (inItem->leaf.downloadFileSpecIsValid), and one Assertion failure: (err == noErr).
- Command exited with code 0 and no error message.

## Concepts
- Apple Music logging
- AMP Core assertions
- assertion failure
- err -54
- downloadFileSpecIsValid
- SSH log grep

## Files
- `/tmp/music_log_all.txt`

_Importance: 4 · Confidence: 1_
