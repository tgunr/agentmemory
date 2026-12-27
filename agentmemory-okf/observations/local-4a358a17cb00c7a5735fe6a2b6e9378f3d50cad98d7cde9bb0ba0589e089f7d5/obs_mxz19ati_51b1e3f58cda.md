---
type: CommandRun
title: YouTube embed playability check failed to parse both videos
description: Executed Python code using curl and regex to inspect YouTube embed player responses
resource: agentmemory://observation/obs_mxz19ati_51b1e3f58cda
tags: ["YouTube embed", "ytInitialPlayerResponse", "playabilityStatus", "regex parsing", "curl", "commandrun"]
timestamp: 2026-12-22T18:24:16.902513+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 2
confidence: 1
---
# Summary

The agent ran a diagnostic script to determine whether two YouTube videos are playable by parsing embed pages for ytInitialPlayerResponse. The parsing regex failed for both videos despite substantial HTML responses, indicating the expected embedded data format or page structure differed from the assumed pattern.

## Facts
- Checked two YouTube video IDs: ieXn7Tb7IoA and AywQegBaKho.
- Both fetches returned HTML but the ytInitialPlayerResponse regex did not match, printing "no parse".
- Returned HTML sizes were 151393 bytes for ieXn7Tb7IoA and 151363 bytes for AywQegBaKho.
- The script fetched https://www.youtube.com/embed/{vid} with a Chrome user-agent and attempted JSON extraction of playabilityStatus.status and playabilityStatus.reason.
- Command exited with code 0 and produced 56 bytes of stdout; no error was reported.

## Concepts
- YouTube embed
- ytInitialPlayerResponse
- playabilityStatus
- regex parsing
- curl

_Importance: 2 · Confidence: 1_
