---
type: FileRead
title: pin_hermes_tree_on_pythonpath function in /tmp/recon6.txt
description: Read Python function that pins repo_root and committed dependency site-packages to worker PYTHONPATH
resource: agentmemory://observation/obs_munxlrj2_56a9d36e3bd6
tags: ["PYTHONPATH isolation", "dependency pinning", "cron worker bootstrap", "site-packages", "purelib", "fileread"]
timestamp: 2026-09-30T09:57:25.020358+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

Read /tmp/recon6.txt revealing a 22-line Python function that manages worker environment PYTHONPATH by pinning the repository root and committed dependency generation's site-packages ahead of existing entries. The function deliberately avoids modifying os.environ and skips pinning when repo_root is already the interpreter purelib, preventing site-packages from shadowing the stdlib in wheel/pipx/uv-tool installs. This is core to the cron worker boot sequence, which leases the committed generation before any third-party import.

## Facts
- Function pin_hermes_tree_on_pythonpath(worker_env: dict, repo_root: Path) -> dict prepends repo_root and committed dependency site-packages to worker_env PYTHONPATH, never os.environ
- Skipped when repo_root equals interpreter's purelib (wheel/pipx/uv-tool installs where cron/ is already in site-packages)
- Pinned order mirrors activate_dependencies' sys.path; cron worker boot via cron/worker_bootstrap.py re-selects and leases committed generation before third-party imports, exiting if unavailable
- Implementation dedups entries with dict.fromkeys and joins with os.pathsep
- Uses helpers _installed_purelib() and _committed_dependency_site_packages(Path(root))

## Concepts
- PYTHONPATH isolation
- dependency pinning
- cron worker bootstrap
- site-packages
- purelib

## Files
- `/tmp/recon6.txt`

_Importance: 4 · Confidence: 1_
