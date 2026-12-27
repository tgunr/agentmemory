---
type: file_edit
title: Reworked ARCHITECTURE.md file access section to remove sandboxing
description: Replaced sandboxed path-boundary docs with unrestricted server-mediated access
resource: agentmemory://observation/obs_mupva2n6_b8f8b5e02015
tags: ["file access policy", "sandbox removal", "server-mediated file picker", "path boundaries", "file_edit"]
timestamp: 2026-10-01T18:27:52.672287+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 7
confidence: 1
---
# Summary

The architecture documentation was updated to reflect that the browser file picker no longer enforces a sandbox boundary. Instead, server-mediated browsing starts at the user's home directory with access to any path readable by the server process, and tagging job input/output directories are not path-restricted. This removes the previous sandboxed/unrestricted dual-mode behavior from the documented design.

## Facts
- File edited: /Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md
- Section renamed from "Sandboxing and path boundaries" to "File access and path boundaries"
- Removed references to IMGTAGPLUS_SANDBOX_DIR, ./sandbox, and IMGTAGPLUS_FFSA=1 unrestricted mode
- Removed statement that input and output_dir are checked against sandbox boundary before a web job starts
- New docs state browsing starts at the user's home directory and can navigate anywhere the server process can read
- New docs state input and output_dir for tagging jobs are not path-restricted

## Concepts
- file access policy
- sandbox removal
- server-mediated file picker
- path boundaries

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md`

_Importance: 7 · Confidence: 1_
