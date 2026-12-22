---
type: FileRead
title: Claude-to-OKF migration script main loop
description: Lines 295-345 of ~/.hermes/scripts/claude_to_okf.py showing conversation/project processing
resource: agentmemory://observation/obs_mtj69ujp_9a3f63f93965
tags: ["conversation migration", "manifest tracking", "dry-run mode", "UUID deduplication", "fileread"]
timestamp: 2026-09-01T21:21:32.386321+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

Read lines 295-345 of the claude_to_okf.py migration script, revealing the core loop that deduplicates, renders, and writes conversations to disk, always writes project metadata, supports dry-run sampling, and appends a manifest of imported conversation IDs when not in dry-run mode.

## Facts
- Script path: ~/.hermes/scripts/claude_to_okf.py
- Conversations are deduplicated by uuid using an `already` set; duplicates are skipped
- Each conversation is rendered via render_conversation(conv); exceptions increment error counter and continue
- Empty renders are skipped; dry-run mode prints a sample of content without writing files
- Written conversation filenames/content are saved; new IDs appended to new_ids list
- Projects are always written (small metadata/knowledge docs) via render_project(pj)
- Summary printed showing written, skipped duplicates, empty, errors, and project counts
- If not dry-run and conversations were written, append_manifest(new_ids, conv_path, src_sha) updates the manifest

## Concepts
- conversation migration
- manifest tracking
- dry-run mode
- UUID deduplication

## Files
- `~/.hermes/scripts/claude_to_okf.py`

_Importance: 3 · Confidence: 1_
