---
type: CommandRun
title: Searched hermes-okf daily archives for fuse/black powder references
description: No matches found across three tar.gz snapshots
resource: agentmemory://observation/obs_mxxyei4p_c63fb18460ca
tags: ["archive search", "tar.gz grep", "commandrun"]
timestamp: 2026-12-22T00:16:34.633731+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

Looked for references to "fuse black powder", "black powder coating", or hash "3fb2e095" across three daily hermes-okf archive snapshots (Dec 19-21, 2026). None of the archives contained any matching content, indicating the terms were either added after Dec 21 or never present in these snapshots.

## Facts
- Searched three archives: hermes-okf-20261219.tar.gz, hermes-okf-20261220.tar.gz, hermes-okf-20261221.tar.gz under ~/data/hermes-okf/
- Search terms: "fuse black powder", "black powder coating", "3fb2e095"
- No matches returned from any archive; command exited 0 with no output lines
- Command used tar -xzOf to stream decompressed archive contents piped to grep -il

## Concepts
- archive search
- tar.gz grep

## Files
- `~/data/hermes-okf/hermes-okf-20261219.tar.gz`
- `~/data/hermes-okf/hermes-okf-20261220.tar.gz`
- `~/data/hermes-okf/hermes-okf-20261221.tar.gz`

_Importance: 4 · Confidence: 1_
