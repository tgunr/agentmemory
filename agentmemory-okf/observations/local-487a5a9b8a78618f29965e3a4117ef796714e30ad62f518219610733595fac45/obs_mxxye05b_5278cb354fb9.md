---
type: CommandRun
title: Inspect hermes-okf archive contents
description: Listed a tar.gz archive and searched for two hash-named files
resource: agentmemory://observation/obs_mxxye05b_5278cb354fb9
tags: ["tar archive inspection", "gzip archive listing", "filename search", "commandrun"]
timestamp: 2026-12-22T00:16:11.327272+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

A terminal command listed the contents of a local archive and searched for two specific filename fragments. The archive is large and contains many markdown session/log-style files, but none matching the two requested hash fragments.

## Facts
- Command inspected ~/data/hermes-okf/hermes-okf-20261220.tar.gz using tar -tzf and grep.
- The archive contains 1496 entries.
- No entries matched the search patterns 3fb2e095 or 8db7e3ff.
- Archive entries include markdown files with names such as 20260719_032058_f6d3a962.md, local-*.md, and cron_*.md.

## Concepts
- tar archive inspection
- gzip archive listing
- filename search

## Files
- `~/data/hermes-okf/hermes-okf-20261220.tar.gz`

_Importance: 2 · Confidence: 1_
