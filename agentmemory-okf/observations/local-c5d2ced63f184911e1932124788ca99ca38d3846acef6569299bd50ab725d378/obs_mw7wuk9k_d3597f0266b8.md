---
type: CommandRun
title: Investigation of Resource Temporarily Unavailable error
description: Testing file deletion and visibility on mounted volume vs remote server
resource: agentmemory://observation/obs_mw7wuk9k_d3597f0266b8
tags: ["Resource temporarily unavailable", "EAGAIN error", "Network File System (NFS) issues", "Mounted volumes", "commandrun"]
timestamp: 2026-11-08T14:11:21.742577+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

The user attempted to delete files from a mounted volume on a Mac, but encountered 'Resource temporarily unavailable' errors. Comparing local views with the remote server view shows the files are present on the server, indicating a mounting or filesystem locking issue on the client side.

## Facts
- Local attempts to list or remove files in /Volumes/design/.hermes-streamtest failed with 'Resource temporarily unavailable'.
- The files 'a_plain.txt' and 'b_withattr.txt' exist and are visible on the remote server (10.1.2.1) at /beta/design/.hermes-streamtest.
- Local 'rm' commands failed with exit code 1.

## Concepts
- Resource temporarily unavailable
- EAGAIN error
- Network File System (NFS) issues
- Mounted volumes

## Files
- `/Volumes/design/.hermes-streamtest/a_plain.txt`
- `/Volumes/design/.hermes-streamtest/b_withattr.txt`

_Importance: 5 · Confidence: 1_
