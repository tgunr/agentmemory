---
type: CommandRun
title: Duplicate file scan found 492 groups saving ~27.6 MB
description: Python script scanned /Users/davec/Documents for duplicates by size then SHA-256
resource: agentmemory://observation/obs_mxvx1l76_d15dcd071737
tags: ["duplicate file detection", "SHA-256 hashing", "file deduplication", "commandrun"]
timestamp: 2026-12-20T14:03:00.112872+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 5
confidence: 1
---
# Summary

A Python script walked /Users/davec/Documents, grouped files by size, verified candidates with SHA-256 hashing, and selected canonical copies based on name suffix and path length heuristics. It found 492 true duplicate groups comprising 731 duplicate files worth approximately 27.6 MB of potential space savings, and wrote a detailed JSON report to the scratch cache directory.

## Facts
- Scanned /Users/davec/Documents, skipping .DS_Store files and symlinks
- 11,364 size-candidate groups containing 52,970 files
- 492 true duplicate groups identified via SHA-256 hash verification
- 731 duplicate files (excluding canonicals) with ~28,889,847 bytes (~27.6 MB) potential savings
- Canonical selection prefers files without " 2"/" 3" suffix, without "copy" in name, shorter path, then alphabetical
- Full report saved to /Users/davec/.hermes/profiles/documents/cache/scratch/duplicate_rescan_report.json
- Largest duplicates: ~8.85 MB Finance .ibank conflicted copy pairs

## Concepts
- duplicate file detection
- SHA-256 hashing
- file deduplication

## Files
- `/Users/davec/Documents`
- `/Users/davec/.hermes/profiles/documents/cache/scratch/duplicate_rescan_report.json`

_Importance: 5 · Confidence: 1_
