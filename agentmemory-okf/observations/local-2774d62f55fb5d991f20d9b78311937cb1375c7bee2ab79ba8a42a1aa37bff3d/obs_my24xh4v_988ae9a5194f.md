---
type: CommandRun
title: himalaya envelope list displays recent Gmail headers
description: Terminal command listing Gmail envelope metadata via himalaya CLI
resource: agentmemory://observation/obs_my24xh4v_988ae9a5194f
tags: ["himalaya CLI", "Gmail envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-24T22:30:22.207915+00:00
source: agentmemory
session_id: local-2774d62f55fb5d991f20d9b78311937cb1375c7bee2ab79ba8a42a1aa37bff3d
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the 40 most recent Gmail email envelopes, then filtered rows 4-60 and extracted columns 1, 3, 4, and 5 using the ┆ delimiter. The output reveals an active "Hermes Agent" email thread from davec@mac.com alongside newsletters and notifications dated 2026-12-24, indicating routine email inspection rather than an error or file change.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 40 2>&1 | sed -n '4,60p' | awk -F'┆' '{print $1,$3,$4,$5}'
- Tool: terminal; status ok; duration 774ms; no error
- Output shows email IDs 115000-115016 with subjects, senders, and timestamps
- Dominant thread: "Re: Hermes Agent" from davec@mac.com, timestamps in -06:00 timezone
- Other senders: Quora Digest, MyMiniFactory, Plex, The Termly Team, VEVOR with +00:00 timestamps
- Output uses box-drawing table format with ┆ column delimiter, columns extracted by awk

## Concepts
- himalaya CLI
- Gmail envelope list
- terminal command

_Importance: 3 · Confidence: 1_
