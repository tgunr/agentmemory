---
type: CommandRun
title: Searched binary manifest for lastSessionId keys
description: Scanned /tmp/hermes-ls-snapshot for hermes.desktop.lastSessionId entries
resource: agentmemory://observation/obs_mtye82mr_66a7fec92a40
tags: ["leveldb manifest binary format", "session storage", "key-value encoding", "commandrun"]
timestamp: 2026-09-12T13:00:39.107433+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A Python script scanned binary files in /tmp/hermes-ls-snapshot for hermes.desktop.lastSessionId and found numerous matches in MANIFEST-000001. The data reveals a leveldb-like binary manifest storing session IDs keyed by profile (default, develop), interleaved with related desktop state keys. This matters for understanding how Hermes persists session state and for any future migration or recovery tooling.

## Facts
- Command searched all files in /tmp/hermes-ls-snapshot for the byte string hermes.desktop.lastSessionId
- Matches found only in MANIFEST-000001 at offsets: 119168, 329114, 329507, 427160, 427270, 427380, 431720, 431804, 615243, 615636, 621357 (output truncated)
- Storage format appears to be leveldb-style manifest with length-prefixed binary key-value pairs
- Key variants observed: hermes.desktop.lastSessionId.profile.default and hermes.desktop.lastSessionId.profile.develop
- Adjacent keys in same chunks include hermes.desktop.inflightTurnJournal.v1, hermes.desktop.zoomLevel, hermes:composer-drafts:v3
- Values contain encoded binary data (likely timestamps/offsets) followed by META:file:// or META:devtools://devtools markers

## Concepts
- leveldb manifest binary format
- session storage
- key-value encoding

## Files
- `/tmp/hermes-ls-snapshot/MANIFEST-000001`

_Importance: 5 · Confidence: 1_
