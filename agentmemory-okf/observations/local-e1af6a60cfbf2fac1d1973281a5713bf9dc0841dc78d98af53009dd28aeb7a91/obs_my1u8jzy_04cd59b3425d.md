---
type: CommandRun
title: Himalaya Gmail search for Aquamacs email
description: Terminal search found one Aquamacs beta announcement and no results for from duncan.
resource: agentmemory://observation/obs_my1u8jzy_04cd59b3425d
tags: ["himalaya email search", "Aquamacs", "Gmail account", "commandrun"]
timestamp: 2026-12-24T17:31:03.358239+00:00
source: agentmemory
session_id: local-e1af6a60cfbf2fac1d1973281a5713bf9dc0841dc78d98af53009dd28aeb7a91
importance: 2
confidence: 1
---
# Summary

The terminal used the himalaya CLI to search Gmail for an Aquamacs-related message and for mail from duncan. It identified a single Aquamacs 4.0 beta development email while the duncan search returned no matches.

## Facts
- Ran himalaya envelope search with Gmail account for subject Aquamacs.
- Found one message: ID 114973, flags *, subject Re: [aquamacs-devel] Aquamacs 4.0 beta is available, from fduncanh, dated 2026-12-24 00:07-05:00, size 15.43 KiB.
- A second search for from duncan returned an empty envelope table with exit code 0 and no error.
- Command output was truncated by head -8 for each search and completed successfully in about 1673 ms.

## Concepts
- himalaya email search
- Aquamacs
- Gmail account

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
