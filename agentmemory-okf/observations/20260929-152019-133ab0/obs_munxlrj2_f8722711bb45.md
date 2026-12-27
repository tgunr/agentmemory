---
type: FileRead
title: Hermes CLI argv resolution and module import root propagation
description: Read /tmp/recon5.txt containing origin/main code for spawning hermes_cli workers
resource: agentmemory://observation/obs_munxlrj2_f8722711bb45
tags: ["hermes_cli module resolution", "spawned worker process environment", "PATH shadowing security", "sys.executable -m invocation", "fileread"]
timestamp: 2026-09-30T09:57:25.020321+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 6
confidence: 1
---
# Summary

Read a recon file showing origin/main Python logic for safely resolving the hermes CLI command argv and propagating the module import root to child worker processes. The code prevents PATH-based shadowing attacks and ensures spawned workers can import hermes_cli despite scrubbed PYTHONPATH.

## Facts
- _propagate_module_import_root injects the running install's package root into env PYTHONPATH when cmd is ['-m', 'hermes_cli.main'], fixing spawned children that otherwise cannot import the package (#122299, #122487, #122500)
- _resolve_hermes_argv resolves hermes invocation priority: HERMES_BIN (path or PATH), then sys.executable -m hermes_cli.main if importable, then which('hermes'); module argv wins over PATH to prevent attacker-planted hermes shadowing (#111569)
- Windows batch shims (.cmd/.bat) are unsafe as argv[0] and fall back to module form via _hermes_path_argv
- Code references cron.scheduler_worker_env.pin_hermes_tree_on_pythonpath and mirrors gateway.run._resolve_hermes_bin

## Concepts
- hermes_cli module resolution
- spawned worker process environment
- PATH shadowing security
- sys.executable -m invocation

## Files
- `/tmp/recon5.txt`

_Importance: 6 · Confidence: 1_
