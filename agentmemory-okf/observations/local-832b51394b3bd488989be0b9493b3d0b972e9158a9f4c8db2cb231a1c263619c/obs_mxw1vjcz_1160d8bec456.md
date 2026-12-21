---
type: CommandRun
title: Hermes binary location command exited with code 2
description: Searched /home/davec/.hermes directories for hermes executable
resource: agentmemory://observation/obs_mxw1vjcz_1160d8bec456
tags: ["terminal command execution", "binary path resolution", "Hermes CLI", "shell exit codes", "commandrun"]
timestamp: 2026-12-20T16:18:15.875955+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

A terminal command was run to discover the Hermes CLI binary across several directories under /home/davec/.hermes. It successfully listed tirith, uv, and uvx in /home/davec/.hermes/bin/ and resolved hermes to /home/davec/.hermes/hermes-agent/.hermes/bin/hermes, but exited with code 2, likely because the final directory /home/davec/.hermes/profiles/free/bin does not exist.

## Facts
- Command: ls /home/davec/.hermes/bin/ 2>/dev/null; echo "---"; which hermes 2>/dev/null; ls /home/davec/.hermes/profiles/free/bin 2>/dev/null
- Found executables tirith, uv, uvx in /home/davec/.hermes/bin/
- Located hermes at /home/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Command returned exit code 2 despite producing output, likely from missing /home/davec/.hermes/profiles/free/bin directory
- Task ID: a6e7c928-02a0-49ff-99ff-3c796c031d9d; Tool call ID: call-f6afb5da-aadb-43a2-b2e1-fa7eba163699

## Concepts
- terminal command execution
- binary path resolution
- Hermes CLI
- shell exit codes

## Files
- `/home/davec/.hermes/bin/`
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/home/davec/.hermes/profiles/free/bin`

_Importance: 4 · Confidence: 1_
