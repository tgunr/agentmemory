---
type: CommandRun
title: Markdown copy blocked by macOS permissions
description: Terminal command failed to list target directory after copying files
resource: agentmemory://observation/obs_mucimpjq_08b122974964
tags: ["macOS permissions", "TCC", "file copy", "permission denied", "commandrun"]
timestamp: 2026-09-22T10:12:46.932942+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to create /Users/davec/Documents/Eviction, copy Markdown files from /Users/davec/Downloads/Eviction into it, and count the copied .md files. The operation failed with "Operation not permitted" when listing the target directory, likely due to macOS folder access permissions (TCC). The count returned 0 and the exit code was 0 because the pipeline's final command (wc -l) succeeded despite the ls failure.

## Facts
- Command: mkdir -p /Users/davec/Documents/Eviction && cp -p /Users/davec/Downloads/Eviction/*.md /Users/davec/Documents/Eviction/ 2&>1 && ls -la /Users/davec/Documents/Eviction/ | grep ".md" | wc -l
- Error: ls: /Users/davec/Documents/Eviction/: Operation not permitted
- Markdown file count returned: 0
- Exit code: 0 (pipeline exit code from wc -l, masking the ls failure)
- Source directory: /Users/davec/Downloads/Eviction/
- Target directory: /Users/davec/Documents/Eviction/
- Timestamp: 2026-09-22T10:12:46.932942+00:00

## Concepts
- macOS permissions
- TCC
- file copy
- permission denied

## Files
- `/Users/davec/Documents/Eviction/`
- `/Users/davec/Downloads/Eviction/`

_Importance: 5 · Confidence: 1_
