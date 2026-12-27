---
type: CommandRun
title: cat project.yml fails with Resource deadlock avoided
description: Terminal command in /Users/davec/Desktop/DXF
resource: agentmemory://observation/obs_muo091p2_f9effb5af3d2
tags: ["terminal command execution", "file I/O resource deadlock", "shell redirect", "commandrun"]
timestamp: 2026-09-30T11:11:30.515603+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The terminal command attempted to copy project.yml to /tmp/proj.yml but cat failed with "Resource deadlock avoided". The redirect still created an empty 0-byte file at /tmp/proj.yml. Exit code was 0 because the subsequent ls command succeeded despite the earlier cat failure.

## Facts
- Command: cd /Users/davec/Desktop/DXF && cat project.yml > /tmp/proj.yml; ls -la /tmp/proj.yml
- cat stderr: cat: project.yml: Resource deadlock avoided
- /tmp/proj.yml created with 0 bytes (empty file)
- Exit code 0 because ls succeeded after cat error

## Concepts
- terminal command execution
- file I/O resource deadlock
- shell redirect

## Files
- `/Users/davec/Desktop/DXF/project.yml`
- `/tmp/proj.yml`

_Importance: 3 · Confidence: 1_
