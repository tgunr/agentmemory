---
type: CommandRun
title: Searched docs for sandbox and FFSA configuration in imgtagplus
description: Grep of README.md, docs/*.md, pyproject.toml and cli.py imports
resource: agentmemory://observation/obs_mupv5p4d_8eae99d13cb8
tags: ["sandbox path boundary", "IMGTAGPLUS_FFSA", "IMGTAGPLUS_SANDBOX_DIR", "headless CLI", "HTTP 403 access denied", "commandrun"]
timestamp: 2026-10-01T18:24:28.522627+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

The command searched documentation and CLI source to clarify how the imgtagplus web sandbox and full-file-system-access option behave. Key finding: sandbox enforcement is server-side only, while the headless CLI path is unrestricted for local paths.

## Facts
- Sandboxing applies only to the web server flow; default is sandboxed with root set by IMGTAGPLUS_SANDBOX_DIR or ./sandbox.
- Full file system access is enabled by IMGTAGPLUS_FFSA=1; unset or other values keep sandbox mode.
- Both input and output_dir are checked against the sandbox boundary before a web job starts; violations return HTTP 403 with "Path is outside the sandbox".
- The CLI headless path does not enforce the server sandbox and operates on the user-supplied local input path.
- imgtagplus/cli.py imports argparse, json, os, signal, subprocess, sys, tempfile, time and urllib.error.
- .env* patterns are gitignored to prevent committing secrets or local overrides.

## Concepts
- sandbox path boundary
- IMGTAGPLUS_FFSA
- IMGTAGPLUS_SANDBOX_DIR
- headless CLI
- HTTP 403 access denied

## Files
- `README.md`
- `docs/API.md`
- `docs/ARCHITECTURE.md`
- `docs/OPERATIONS.md`
- `imgtagplus/cli.py`

_Importance: 2 · Confidence: 1_
