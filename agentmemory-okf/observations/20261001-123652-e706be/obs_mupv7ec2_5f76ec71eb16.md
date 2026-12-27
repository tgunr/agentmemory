---
type: file_edit
title: Reworded sandbox section in API.md to document unrestricted file access
description: Patch to docs/API.md replaced detailed IMGTAGPLUS_FFSA sandbox explanation with a simple no-path-restrictions note
resource: agentmemory://observation/obs_mupv7ec2_5f76ec71eb16
tags: ["sandbox behavior", "file access restrictions", "IMGTAGPLUS_FFSA environment variable", "IMGTAGPLUS_SANDBOX_DIR environment variable", "web server file browsing", "tagging job input/output paths", "documentation update", "file_edit"]
timestamp: 2026-10-01T18:25:47.855703+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A documentation patch simplified the sandbox description in docs/API.md to state that the web server performs no path restrictions. This aligns the docs with behavior where browse requests start at the home directory and tagging accepts arbitrary input/output_dir paths.

## Facts
- Edit applied to /Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md around line 358
- Removed a "Sandbox behavior" section covering IMGTAGPLUS_FFSA unset vs "1", IMGTAGPLUS_SANDBOX_DIR or ./sandbox default root, browse/tagging constraints, full filesystem access via IMGTAGPLUS_FFSA=1, and the note that CLI headless path is not sandboxed
- Replaced it with a "File access behavior" section stating the web server flow has no path restrictions: browsing starts at the user's home directory and tagging jobs accept any caller-provided input / output_dir paths
- Patch succeeded; lint was skipped because no linter applies to .md files

## Concepts
- sandbox behavior
- file access restrictions
- IMGTAGPLUS_FFSA environment variable
- IMGTAGPLUS_SANDBOX_DIR environment variable
- web server file browsing
- tagging job input/output paths
- documentation update

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`

_Importance: 5 · Confidence: 1_
