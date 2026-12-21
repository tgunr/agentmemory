---
type: CommandRun
title: Hermes binary discovery command failed with exit 2
description: Post-tool-call observation for task a6e7c928
resource: agentmemory://observation/obs_mxw1yx1n_f760238f63e9
tags: ["hermes binary discovery", "PATH environment inspection", "command exit code handling", "commandrun"]
timestamp: 2026-12-20T16:20:53.579374+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A terminal command to locate hermes executables and inspect the environment PATH executed but returned exit code 2. Multiple hermes binaries were discovered across hermes-agent and various install environment venvs, with the active hermes resolved at /home/davec/.hermes/hermes-agent/.hermes/bin/hermes. kilocode is available at /usr/bin/kilocode. The error indicates part of the command (likely the ls of profiles/free/bin) failed.

## Facts
- Command searched /home/davec/.hermes for hermes executables and checked PATH and which for hermes/kilocode
- 10 hermes binary paths found across hermes-agent and multiple install environments
- PATH includes hermes-agent bin, multiple venv bin directories, and hermes tools (python-3.14.9, cua-driver, ffmpeg, npm, pnpm, node, ripgrep)
- command -v hermes returns /home/davec/.hermes/hermes-agent/.hermes/bin/hermes
- command -v kilocode returns /usr/bin/kilocode
- Exit code was 2 (error), ls of /home/davec/.hermes/profiles/free/bin likely failed
- Task ID: a6e7c928-02a0-49ff-99ff-3c796c031d9d

## Concepts
- hermes binary discovery
- PATH environment inspection
- command exit code handling

## Files
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/usr/bin/kilocode`

_Importance: 5 · Confidence: 1_
