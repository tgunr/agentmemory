---
type: Search
title: Sandbox references found across imgtagplus-fork
description: search_files for sandbox|sandboxed|security-scoped|SecurityScoped|bookmarkData in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muptgyng_b4ac8a448ce9
tags: ["sandbox security", "web UI sandbox mode", "IMGTAGPLUS_SANDBOX_DIR", "server-side sandbox enforcement", "CLI headless sandbox bypass", "search"]
timestamp: 2026-10-01T17:37:14.855226+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 6
confidence: 1
---
# Summary

A content search for sandbox-related terms across the imgtagplus-fork repository surfaced documentation and code confirming that the web UI runs in sandbox mode by default, with the sandbox root controlled by IMGTAGPLUS_SANDBOX_DIR or ./sandbox. Enforcement happens server-side for browse and tag requests, while the headless CLI bypasses the sandbox layer entirely. This establishes the project's security boundary model and where sandbox configuration is applied.

## Facts
- Search returned 30 matches across 8 files
- Web UI defaults to sandboxed browsing unless full file system access is explicitly enabled (SPEC.md line 11)
- Sandbox root is IMGTAGPLUS_SANDBOX_DIR env var or ./sandbox (docs/ARCHITECTURE.md line 214, docs/OPERATIONS.md line 69)
- CLI headless path does not enforce the server sandbox; it operates on whichever local input path the user passes (docs/API.md line 387, docs/OPERATIONS.md line 71)
- build/lib/imgtagplus/cli.py exposes --sandbox and --sandbox-dir arguments and sets IMGTAGPLUS_SANDBOX_DIR env when starting the server daemon
- Sandbox enforcement lives in the server, not the frontend (docs/ARCHITECTURE.md line 242)
- 403 errors are returned for paths outside sandbox or permission denied (docs/API.md lines 172, 180, 246)

## Concepts
- sandbox security
- web UI sandbox mode
- IMGTAGPLUS_SANDBOX_DIR
- server-side sandbox enforcement
- CLI headless sandbox bypass

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CONTRIBUTING.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/build/lib/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/README.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/OPERATIONS.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CHANGELOG.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md`

_Importance: 6 · Confidence: 1_
