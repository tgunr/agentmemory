---
type: CommandRun
title: iTunes API lookup returns 26 Tommy T. tracks
description: curl to itunes.apple.com/lookup for artist 1893245704, parsed with python3
resource: agentmemory://observation/obs_mxyz2p5k_4304ea3dfcb6
tags: ["iTunes Search API", "JSON response parsing", "Shell command execution", "inline Python execution", "commandrun"]
timestamp: 2026-12-22T17:23:09.656011+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command queried the iTunes Lookup API for artist ID 1893245704 and used python3 to parse the JSON response. It returned 26 song entries for Tommy T., all singles released between April and December 2026, primarily Soft Rock with some Pop/Rock and Rock tracks. The command was flagged for inline script execution (-c flag) but auto-approved via a saved user preference.

## Facts
- Tool: terminal, command ran in /tmp with 120s timeout
- API: https://itunes.apple.com/lookup?id=1893245704&entity=song&limit=500
- Result count: 26 tracks, all wrapperType track by artist Tommy T.
- Genres include Soft Rock, Pop/Rock, and Rock; release dates from 2026-04-14 to 2026-12-03
- All results are singles; track numbers are 1
- Exit code 0, duration 993ms, status ok; command auto-approved after inline-script flag

## Concepts
- iTunes Search API
- JSON response parsing
- Shell command execution
- inline Python execution

_Importance: 4 · Confidence: 1_
