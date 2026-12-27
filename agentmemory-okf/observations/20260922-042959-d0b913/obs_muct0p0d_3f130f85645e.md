---
type: CommandRun
title: Compared pasted Kilo key against stored hermes KILOCODE_API_KEY
description: Keys do not match; debugging authentication mismatch
resource: agentmemory://observation/obs_muct0p0d_3f130f85645e
tags: ["API key comparison", "authentication debugging", "commandrun"]
timestamp: 2026-09-22T15:03:35.579472+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A pasted Kilo API key was saved to /tmp/kilo.key and compared byte-for-byte against the KILOCODE_API_KEY in /Users/davec/.hermes/.env. The two keys differ, indicating the pasted credential is not the one currently configured in hermes.

## Facts
- Pasted key written to /tmp/kilo.key (312 bytes, sha256 prefix 4619a8972cd4)
- Stored hermes key from /Users/davec/.hermes/.env (sha256 prefix 75ae0976bc82)
- cmp result: DIFFERENT keys
- Key file permissions set to 600 via umask 077

## Concepts
- API key comparison
- authentication debugging

## Files
- `/tmp/kilo.key`
- `/Users/davec/.hermes/.env`

_Importance: 5 · Confidence: 1_
