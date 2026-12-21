---
type: CommandRun
title: Verified Hermes.popclipext.zip attachments and md5 checksums
description: Terminal listing of kanban attachment directories with md5sum output
resource: agentmemory://observation/obs_mxueondo_f7b0ac93c9c3
tags: ["file integrity verification", "md5sum checksum", "kanban attachments", "commandrun"]
timestamp: 2026-12-19T12:41:17.148333+00:00
source: agentmemory
session_id: local-e4572b5cd4dbc76cf77293b814cda11d5f44715eb351ee086daa72b9f11fb8c4
importance: 4
confidence: 1
---
# Summary

A terminal command listed six kanban attachment directories and computed MD5 checksums for Hermes.popclipext.zip where present. Three directories held the zip with distinct hashes, indicating different versions; two directories held documentation or test scripts instead. This verifies file integrity across attachment copies.

## Facts
- Command ran in /home/davec/.hermes/kanban/attachments with exit code 0
- Directories t_68d87b6d, t_73196033, and t_910c8483 each contain Hermes.popclipext.zip
- MD5 of t_68d87b6d/Hermes.popclipext.zip: 18696543dadcfb2a9102480548567660
- MD5 of t_73196033/Hermes.popclipext.zip: 98881e8578851bc6aff73bb273c6d7b2
- MD5 of t_910c8483/Hermes.popclipext.zip: e7874fad6857d89d02a5cfbd426d6a44
- t_1d79f8ff contains only INTEGRATION.md (no zip)
- t_cfb53eb2 contains e2e-matrix.js and TESTING.md (no zip)

## Concepts
- file integrity verification
- md5sum checksum
- kanban attachments

## Files
- `/home/davec/.hermes/kanban/attachments`

_Importance: 4 · Confidence: 1_
