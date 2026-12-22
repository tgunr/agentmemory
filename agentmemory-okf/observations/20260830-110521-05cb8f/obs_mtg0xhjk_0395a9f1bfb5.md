---
type: CommandRun
title: Found 5 duplicate am_session IDs in agentmemory markdown files
description: Ran python3 scan over ~/.startup/basic-memory/summary/agentmemory detecting duplicate session identifiers
resource: agentmemory://observation/obs_mtg0xhjk_0395a9f1bfb5
tags: ["duplicate session IDs", "agentmemory markdown files", "am_session header", "commandrun"]
timestamp: 2026-08-30T16:28:39.051622+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

A Python one-liner scanned markdown files for am_session headers and identified 5 session IDs that appear in two files each. The duplicates pair descriptive slug filenames with timestamp-named files, suggesting possible file duplication or naming inconsistency in the agentmemory summary directory.

## Facts
- Scanned .md files in /Users/davec/.startup/basic-memory/summary/agentmemory
- Extracted am_session: values from first 600 bytes of each file using regex ^am_session:\s*(\S+)
- Found 5 duplicate session IDs, each appearing in exactly 2 files
- Duplicate id 2026061309072923008600: web-search-for-slow-roasted-duck-recipes-with-cooking-techni.md and 20260613_090729_23008600.md
- Duplicate id 20260718061804159701: fix-and-audit-agentmemory-observer-plugin-secret-fallback.md and 20260718_061804_159701.md
- Duplicate id 20260718084855083384: diagnosed-bluebubbles-imessage-gateway-authentication-failur.md and 20260718_084855_083384.md
- Duplicate id 20260717190757299949: 20260717_190757_299949.md and standardized-hermes-agentmemory-observer-plugins-and-audited.md
- Duplicate id 20260718081548174516: uv-printing-wood-prep-shellac-specification-update.md and 20260718_081548_174516.md
- Each duplicate pair pairs a descriptive slug filename with a timestamp-based filename

## Concepts
- duplicate session IDs
- agentmemory markdown files
- am_session header

## Files
- `/Users/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 5 · Confidence: 1_
