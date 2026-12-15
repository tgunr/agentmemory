---
type: CommandRun
title: Locate GitKraken installation
description: Searching for GitKraken application path and binaries
resource: agentmemory://observation/obs_mxoluuec_06dd1faa65a5
tags: ["macOS application directory", "PATH environment variable", "CLI binary location", "commandrun"]
timestamp: 2026-12-15T11:15:26.436020+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The system ran a series of commands to locate the GitKraken application and its executable. It confirmed the app is located in the global /Applications directory and a command-line shim exists in /usr/local/bin.

## Facts
- GitKraken is installed at /Applications/GitKraken.app
- The binary /usr/local/bin/gitkraken is available in the PATH
- The user directory ~/Applications/GitKraken.app does not exist

## Concepts
- macOS application directory
- PATH environment variable
- CLI binary location

## Files
- `/Applications/GitKraken.app`
- `/usr/local/bin/gitkraken`

_Importance: 3 · Confidence: 1_
