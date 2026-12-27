---
type: FileRead
title: Read /tmp/recon3.txt with Git branch state and Hermes CLI code
description: post_tool_call hook captured file contents (25 lines, 1401 bytes)
resource: agentmemory://observation/obs_munxk0p3_bac7c6123d52
tags: ["Git branch reconnaissance", "Hermes CLI invocation", "Python module inspection", "fileread"]
timestamp: 2026-09-30T09:56:03.588052+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 3
confidence: 1
---
# Summary

Read /tmp/recon3.txt, a reconnaissance file containing Git branch state for four branches (tg/fix/* and tg/local) with merge-base SHAs and commit-ahead counts relative to origin/main and tg/main, plus Python snippets defining _module_hermes_argv() and _absolute_hermes_path() for Hermes CLI invocation. This appears to be part of a codebase investigation or debugging session tracking local branch divergence and Hermes module import behavior.

## Facts
- File path: /tmp/recon3.txt
- File size: 1401 bytes, 25 total lines, not truncated, not binary
- Branch tg/fix/gateway-profile-terminal-cwd: merge-base f64e4f4f57 (2026-07-08), 14 commits ahead of origin/main and tg/main
- Branch tg/fix/discovered-repos-cross-profile-leak: merge-base 3bdb23de10 (2026-06-30), 9 commits ahead of origin/main and tg/main
- Branch tg/fix/profile-cwd-config-bridge-order: merge-base c06898098b (2026-06-19), 1 commit ahead of origin/main and tg/main
- Branch tg/local: merge-base f58fcc8118 (2026-09-05), 16 commits ahead of origin/main, 7394 commits ahead of tg/main
- Python code defines _module_hermes_argv() returning [sys.executable, "-m", "hermes_cli.main"]
- Python code defines _absolute_hermes_path(path: str) -> str (body truncated in output)

## Concepts
- Git branch reconnaissance
- Hermes CLI invocation
- Python module inspection

## Files
- `/tmp/recon3.txt`

_Importance: 3 · Confidence: 1_
