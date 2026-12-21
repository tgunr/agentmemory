---
type: CommandRun
title: Verified terminal cwd and Hermes agent directory
description: Command run from /Users/davec to inspect Hermes configuration and installation path
resource: agentmemory://observation/obs_mtk2xg90_594501b0e3fc
tags: ["terminal working directory", "Hermes agent installation", "shell path resolution", "commandrun"]
timestamp: 2026-09-02T12:35:41.312975+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 1
confidence: 1
---
# Summary

A terminal probe checked the shell's working directory, the configured terminal.cwd, and the Hermes agent installation directory. The checks succeeded and confirmed the agent directory is present under the user's home configuration path.

## Facts
- Current working directory was /Users/davec.
- terminal.cwd resolved to "." in the current context.
- /Users/davec/.hermes/hermes-agent exists as a directory owned by davec:staff with permissions drwxr-xr-x and size 3296, dated Sep 2 07:28.
- The command exited with code 0 and no error output.

## Concepts
- terminal working directory
- Hermes agent installation
- shell path resolution

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 1 · Confidence: 1_
