---
type: CommandRun
title: PrusaSlicer version check via terminal
description: Verified installed PrusaSlicer 3.0.0-alpha11 on macOS
resource: agentmemory://observation/obs_mupolxd5_58e5ca5ceb93
tags: ["macOS application bundle", "version check", "PrusaSlicer", "command execution security approval", "commandrun"]
timestamp: 2026-10-01T15:21:08.390876+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A terminal command was run to inspect the PrusaSlicer application bundle on macOS. It listed the MacOS directory contents and executed the binary with --version, confirming installation of PrusaSlicer 3.0.0-alpha11. The command required manual user approval after a security scan flagged potential nested executable concerns.

## Facts
- PrusaSlicer app bundle located at /Applications/PrusaSlicer-3.0.0-alpha11.app
- Contents/MacOS/ contains PrusaSlicer and crashpad_handler executables
- Running PrusaSlicer --version returned 3.0.0-alpha11
- Command exit code was 0 with no error
- Command initially blocked by security scan (HIGH: nested executable body could not be resolved) then approved by user

## Concepts
- macOS application bundle
- version check
- PrusaSlicer
- command execution security approval

## Files
- `/Applications/PrusaSlicer-3.0.0-alpha11.app/Contents/MacOS/PrusaSlicer`
- `/Applications/PrusaSlicer-3.0.0-alpha11.app/Contents/MacOS/crashpad_handler`

_Importance: 5 · Confidence: 1_
