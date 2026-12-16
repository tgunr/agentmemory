---
type: CommandRun
title: Search Himalaya envelopes
description: Executing terminal command to filter envelopes by domain
resource: agentmemory://observation/obs_mxoxbgnr_8e5a5e69e93a
tags: ["CLI search", "Himalaya envelope", "domain filtering", "commandrun"]
timestamp: 2026-12-15T16:36:17.559021+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

The user executed a Himalaya CLI command to search for envelopes associated with the domain carltontc.com. No matching envelopes were found in the default account.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default --page-size 100 --json "from carltontc.com"
- The search returned an empty list of envelopes: {"envelopes":[]}
- Exit code was 0 (success)

## Concepts
- CLI search
- Himalaya envelope
- domain filtering

_Importance: 3 · Confidence: 1_
