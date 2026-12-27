---
type: Error
title: Network share /Volumes/design unavailable (Resource temporarily unavailable)
description: All file operations on the mounted volume failing
resource: agentmemory://observation/obs_mw7x9f7r_560082cc8e2d
tags: ["stale mount", "network share", "volume availability", "error"]
timestamp: 2026-11-08T14:22:55.040082+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 6
confidence: 1
---
# Summary

Every operation attempted against /Volumes/design — listing, creating directories, reading existing paths — failed with "Resource temporarily unavailable". This indicates the mounted network share is stale or disconnected, blocking all access to that volume regardless of path or operation type.

## Facts
- ls on /Volumes/design root returned "Resource temporarily unavailable"
- ls on /Volumes/design/.hermes-guishtest returned "Resource temporarily unavailable"
- mkdir /Volumes/design/hvtest failed with "Resource temporarily unavailable"
- mkdir /Volumes/design/.hvtest2 failed with "Resource temporarily unavailable"
- ls on /Volumes/design/.hermes-streamtest returned "Resource temporarily unavailable"
- Both read and write operations fail, indicating a stale or disconnected mount rather than a permissions issue

## Concepts
- stale mount
- network share
- volume availability

## Files
- `/Volumes/design`

_Importance: 6 · Confidence: 1_
