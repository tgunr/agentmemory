---
type: file_write
title: render_panels.py rewritten with CLI, Finder tags, locking, mount check
description: Post-tool-call hook output showing script content replacement
resource: agentmemory://observation/obs_mx90o7zw_92390e866ebc
tags: ["Python script modification", "Finder tags", "atomic file writes", "fcntl file locking", "mount point validation", "file_write"]
timestamp: 2026-12-04T13:25:52.892426+00:00
source: agentmemory
session_id: 20261204_072416_cf42d2
importance: 6
confidence: 1
---
# Summary

A Python script render_panels.py was substantially rewritten to replace its original main() with a CLI-driven scan entrypoint. The new version adds Finder tag-based file exclusion, atomic JSON output, fcntl file locking to prevent concurrent scans, and a mount check enforcing /beta/design for production runs.

## Facts
- File written: /Users/davec/.hermes/cache/scratch/render_panels.py
- Added imports: argparse, errno, fcntl, plistlib, tempfile
- Removed SOURCES, DOWNLOADABLE definitions and stage_source function
- New main() uses argparse with --source, --cache, --test-no-mount-check flags
- Mount validation requires /beta/design unless test override in /tmp trees
- Added fcntl.flock exclusive non-blocking lock on CACHE/.scanner.lock
- Added excluded() function reading Finder tags via os.getxattr with TAG user.DosStream.com.apple.metadata:_kMDItemUserTags:$DATA
- Added atomic_json() writing via mkstemp, fsync, chmod 0644, os.replace
- Hook status ok, duration 1063 ms, no error

## Concepts
- Python script modification
- Finder tags
- atomic file writes
- fcntl file locking
- mount point validation

## Files
- `/Users/davec/.hermes/cache/scratch/render_panels.py`

_Importance: 6 · Confidence: 1_
