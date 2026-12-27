---
type: file_edit
title: Updated OPERATIONS.md file access and sandbox documentation
description: Replaced sandbox controls section with file access behavior for ImgTagPlus web UI and CLI
resource: agentmemory://observation/obs_mupva2t6_dfe0bc661da4
tags: ["file access documentation", "sandbox controls", "environment variables", "ImgTagPlus", "CLI path handling", "file_edit"]
timestamp: 2026-10-01T18:27:52.887392+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 6
confidence: 1
---
# Summary

The documentation was updated to replace an environment-variable sandbox model with a direct file access description for the web UI and CLI. This changes documented security and path behavior, so readers should no longer rely on the removed sandbox variables or ./sandbox default.

## Facts
- Patched /Users/davec/Desktop/DXF/imgtagplus-fork/docs/OPERATIONS.md successfully.
- Removed the Sandbox controls section describing IMGTAGPLUS_FFSA=1 for full file system access and IMGTAGPLUS_SANDBOX_DIR=/path/to/root for the sandbox root.
- Removed the statement that default behavior is sandboxed access rooted at ./sandbox and that headless CLI runs do not apply the server sandbox layer.
- New File access section says the web UI has no path restrictions: browsing starts at the user's home directory and tagging jobs accept any local path the server process can read.
- New section says headless CLI runs operate on whichever input path the user passes locally.
- Patch result included success true and lint skipped because no linter for .md files.
- Warning indicated the file was last read with offset/limit pagination, so remaining pages should be read before overwriting it.

## Concepts
- file access documentation
- sandbox controls
- environment variables
- ImgTagPlus
- CLI path handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/OPERATIONS.md`

_Importance: 6 · Confidence: 1_
