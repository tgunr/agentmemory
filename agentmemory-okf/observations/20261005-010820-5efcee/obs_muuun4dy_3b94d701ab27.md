---
type: CommandRun
title: Tested sourcing autojump.zsh across shell configurations
description: Diagnostic shell script checking zsh sourcing and POSIX emulation
resource: agentmemory://observation/obs_muuun4dy_3b94d701ab27
tags: ["shell sourcing", "zsh options", "POSIX emulation", "autojump", "security scanning", "commandrun"]
timestamp: 2026-10-05T06:08:52.723669+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

A diagnostic script tested sourcing autojump.zsh across multiple zsh configurations and shell emulations to verify compatibility. The script encountered invalid zsh options (emulategsh, emulate_sh) and enumerated available shells on the system. The command was flagged by security scanning as HIGH risk due to unresolved nested executable bodies but was auto-approved.

## Facts
- Command looped through zsh, zsh -f, zsh -o emulategsh, zsh emulate sh, and zsh POSIX emulation to source autojump.zsh
- zsh reported no such option: emulategsh and no such option: emulate_sh
- Available shells found: /opt/homebrew/bin/zsh, /opt/homebrew/bin/bash, /bin/sh, /bin/dash, /bin/ksh
- Exit code was 1; output was truncated with head -3 for each shell test
- Security scan flagged command as HIGH risk due to unresolved nested executable body; auto-approved by smart approval

## Concepts
- shell sourcing
- zsh options
- POSIX emulation
- autojump
- security scanning

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 4 · Confidence: 1_
