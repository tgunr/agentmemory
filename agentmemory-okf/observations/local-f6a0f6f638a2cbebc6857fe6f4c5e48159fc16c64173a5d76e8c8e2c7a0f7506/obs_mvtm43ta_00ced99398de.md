---
type: Error
title: Read of /usr/bin/python3 failed: binary Mach-O executable
description: Attempted text read of the Python 3 interpreter binary returned no content
resource: agentmemory://observation/obs_mvtm43ta_00ced99398de
tags: ["binary file detection", "read_file tool behavior", "Mach-O universal binary", "Python interpreter path", "error"]
timestamp: 2026-10-29T14:02:04.747204+00:00
source: agentmemory
session_id: local-f6a0f6f638a2cbebc6857fe6f4c5e48159fc16c64173a5d76e8c8e2c7a0f7506
importance: 2
confidence: 1
---
# Summary

The agent invoked read_file on /usr/bin/python3, which is the Python 3 interpreter itself rather than a source file. The read failed to return text because the file is a binary Mach-O universal executable. This indicates /usr/bin/python3 is present on the system but must be invoked as a command, not read as text; for interpreter details the agent should use a command such as --version or inspect the real path behind symlinks.

## Facts
- Path read: /usr/bin/python3
- file_size: 200560 bytes (195.9 KB)
- is_binary: true, is_image: false, truncated: false, total_lines: 0
- Detected as Mach-O universal binary / Java class
- Error: "Binary file ... cannot display as text."; not_found: false
- No text content was returned

## Concepts
- binary file detection
- read_file tool behavior
- Mach-O universal binary
- Python interpreter path

## Files
- `/usr/bin/python3`

_Importance: 2 · Confidence: 1_
