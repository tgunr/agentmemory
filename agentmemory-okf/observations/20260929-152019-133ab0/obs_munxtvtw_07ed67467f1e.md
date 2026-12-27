---
type: FileRead
title: Upstream fix for kanban hermes_cli argv import root
description: Read /tmp/upstream_fix.txt with upstream commit and test notes for the same bug
resource: agentmemory://observation/obs_munxtvtw_07ed67467f1e
tags: ["hermes_cli", "PYTHONPATH propagation", "module import root", "kanban dispatcher", "spawn environment", "GitHub issue 122299", "fileread"]
timestamp: 2026-09-30T10:03:43.842319+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 7
confidence: 1
---
# Summary

A read of /tmp/upstream_fix.txt surfaced the exact upstream change that fixes the same kanban worker import failure. It explains the dispatcher check versus the scrubbed spawned child environment and prescribes propagating the install package root to the worker PYTHONPATH.

## Facts
- The file documents upstream commit 7e3b34ca84 dated 2026-09-28 03:37:09 -0700, message fix(kanban): carry the module argv's import root to the worker env.
- The bug is that the dispatcher's _resolve_hermes_argv proves hermes_cli importable in the gateway process, where a store-python shim has the repo root on sys.path in-process, but the spawned bare sys.executable -m hermes_cli.main child runs from the task workspace with a scrubbed PYTHONPATH and cannot import the package, dying before work and causing board auto-block #122299.
- The fix keeps module-over-PATH ordering from da18c20226 / #111569 and instead propagates the running install's package root onto the worker PYTHONPATH, while a resolved shim path keeps owning its own imports.
- The file notes upstream tests covering propagate and module_import_root.

## Concepts
- hermes_cli
- PYTHONPATH propagation
- module import root
- kanban dispatcher
- spawn environment
- GitHub issue 122299

## Files
- `/tmp/upstream_fix.txt`

_Importance: 7 · Confidence: 1_
