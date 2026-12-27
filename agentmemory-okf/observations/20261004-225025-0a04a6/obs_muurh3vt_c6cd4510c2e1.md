---
type: file_write
title: Write interpreter hijack detection probe
description: post_tool_call write_file hook
resource: agentmemory://observation/obs_muurh3vt_c6cd4510c2e1
tags: ["interpreter hijack detection", "Python startup hooks", "sys.meta_path finders", "subprocess Popen tampering", "launchd", "virtualenv", "file_write"]
timestamp: 2026-10-05T04:40:13.285901+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 6
confidence: 1
---
# Summary

A Python diagnostic probe was written to /tmp to locate interpreter-hijack mechanisms. It collects ground-truth process information from the OS (argv, env, ps output) and inspects Python startup internals (sys.modules, sys.meta_path, subprocess.Popen) to detect tampering or unauthorized hooks. The probe is intended to run via launchd inside a virtualenv and spawns a child process per interpreter for comparison.

## Facts
- Wrote /private/tmp/hermes-hijack-probe.py (6827 bytes, verified, lint ok)
- Script captures OS ground truth: ps args/comm, argv, sys.executable, prefix, sys.path, cwd, flags
- Detects startup hooks via sys.modules: sitecustomize, usercustomize, site, runpy
- Inspects sys.meta_path and sys.path_hooks for editable-install or unauthorized finders
- Verifies subprocess.Popen integrity: module path, source length, scans for hermes/tools markers
- References child probe at /tmp/hermes-hijack-child.py reporting pid, ppid, env watch list
- Environment watch targets PYTHON*, DYLD*, VENV*, HERMES*, UV_*, PROTO* variables
- Designed to run under launchd as ~/.venv/bin/python3, spawning one child per interpreter

## Concepts
- interpreter hijack detection
- Python startup hooks
- sys.meta_path finders
- subprocess Popen tampering
- launchd
- virtualenv

## Files
- `/private/tmp/hermes-hijack-probe.py`
- `/tmp/hermes-hijack-child.py`

_Importance: 6 · Confidence: 1_
