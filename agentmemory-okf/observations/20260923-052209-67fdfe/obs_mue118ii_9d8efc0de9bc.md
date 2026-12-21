---
type: CommandRun
title: bitwarden-cli installed via Homebrew
description: macOS package installation with PATH shadow warning
resource: agentmemory://observation/obs_mue118ii_9d8efc0de9bc
tags: ["Homebrew package installation", "PATH shadowing", "Bitwarden CLI", "commandrun"]
timestamp: 2026-09-23T11:35:43.957179+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 4
confidence: 1
---
# Summary

bitwarden-cli was installed using Homebrew on macOS. The installation succeeded with exit code 0, but Homebrew warned that the `bw` executable is shadowed by an existing version at /Users/davec/bin/bw, so the newly installed version won't take precedence in the current PATH.

## Facts
- bitwarden-cli installed successfully via Homebrew (exit code 0)
- Command: brew install bitwarden-cli 2&>1 | tail -5
- Executable 'bw' is shadowed by /Users/davec/bin/bw earlier in PATH
- Homebrew version of bw will not be invoked by default due to shadowing
- SSH host key 192.168.88.7 added to known hosts during installation

## Concepts
- Homebrew package installation
- PATH shadowing
- Bitwarden CLI

## Files
- `/Users/davec/bin/bw`

_Importance: 4 · Confidence: 1_
