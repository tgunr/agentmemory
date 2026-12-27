---
type: FileRead
title: Read Hermes module import root propagation code
description: /tmp/recon5.txt: _propagate_module_import_root and _resolve_hermes_argv
resource: agentmemory://observation/obs_munxqhbs_854c7bea1241
tags: ["Python module path propagation", "Hermes CLI subprocess spawning", "PYTHONPATH pinning", "secure argv resolution", "fileread"]
timestamp: 2026-09-30T10:01:05.076814+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Read the first 60 lines of /tmp/recon5.txt, which shows Python code for propagating the running install's package root onto a module-form worker's Python path so child processes can import hermes_cli. The code prioritizes module-form invocation over PATH lookup to prevent shadowing attacks, with Windows batch shim handling and fallbacks to which("hermes"). This is part of Hermes CLI subprocess spawning logic referenced by multiple issue numbers.

## Facts
- File /tmp/recon5.txt contains 131 lines, 5828 bytes; only first 60 lines were read and output is truncated
- Function _propagate_module_import_root(cmd, env) runs when cmd[1:3] == ["-m", "hermes_cli.main"], then calls pin_hermes_tree_on_pythonpath(env, Path(__file__).resolve().parents[1])
- Function _resolve_hermes_argv resolves hermes invocation priority: $HERMES_BIN (path-like -> absolute; bare names keep PATH semantics, never same-directory file), then sys.executable -m hermes_cli.main, then which("hermes") only when hermes_cli is not importable
- _hermes_path_argv returns absolute path for resolved Hermes shim; on Windows batch shims (.cmd/.bat) fall back to _module_hermes_argv()
- Referenced issue numbers: #122299, #122487, #122500 (child dies before work, board auto-blocks), #112729 (same pin cron's external worker uses), #111569 (PATH-first lookup lets attacker-planted hermes shadow running install)
- Function _absolute_hermes_path expands user and returns absolute path if already absolute, otherwise abspath

## Concepts
- Python module path propagation
- Hermes CLI subprocess spawning
- PYTHONPATH pinning
- secure argv resolution

## Files
- `/tmp/recon5.txt`

_Importance: 5 · Confidence: 1_
