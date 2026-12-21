---
type: CommandRun
title: List Hermes skills directories
description: Terminal command enumerated skills from two Hermes paths
resource: agentmemory://observation/obs_mxw1vdl1_1bd055ce26c7
tags: ["Hermes skills directory", "terminal command enumeration", "skill management", "commandrun"]
timestamp: 2026-12-20T16:18:08.389982+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 3
confidence: 1
---
# Summary

A terminal command successfully enumerated available skill directories under /home/davec/.hermes/profiles/free/skills/ and /home/davec/.hermes/skills/. The output confirmed both paths contain skill folders such as agent-memory-infrastructure, cnc-cam, devops, mcp, and slicer-automation, completing with exit code 0 in 102ms.

## Facts
- Command: ls /home/davec/.hermes/profiles/free/skills/ 2>/dev/null; echo "---hermes-agent skill---"; ls /home/davec/.hermes/skills/ 2>/dev/null | head -50
- Exit code 0, status ok, duration 102ms
- Task ID: a6e7c928-02a0-49ff-99ff-3c796c031d9d; Tool call ID: call-86ede9b6-0fa0-4bfa-8e12-bbec00366061
- Skills listed include agent-memory-infrastructure, cnc-cam, mcp, github, devops, inference-sh, slicer-automation, and many others
- Both directory paths exist and returned skill folder names

## Concepts
- Hermes skills directory
- terminal command enumeration
- skill management

## Files
- `/home/davec/.hermes/profiles/free/skills/`
- `/home/davec/.hermes/skills/`

_Importance: 3 · Confidence: 1_
