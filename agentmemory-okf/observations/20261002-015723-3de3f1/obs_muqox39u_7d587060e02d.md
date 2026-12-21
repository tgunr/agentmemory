---
type: CommandRun
title: Diagnose autojump.zsh parse error and SSH tunnel
description: Shell startup and tunnel investigation via execute_code
resource: agentmemory://observation/obs_muqox39u_7d587060e02d
tags: ["zsh parse error", "autojump", "SSH reverse tunnel", "shell startup diagnostics", "zsh -n syntax check", "commandrun"]
timestamp: 2026-10-02T08:17:35.439880+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 3
confidence: 1
---
# Summary

A diagnostic shell script investigated three issues: a reported parse error in autojump.zsh line 85, an unidentified "tunnel already running" message, and whether the error affects interactive shells. Results show zsh -n is clean but interactive zsh still reports a parse error near `()` at line 85 (`jo() {`); the file is not sourced in zshrc yet the error surfaces in an isolated interactive shell. The tunnel is PID 21802, an SSH reverse tunnel to pve.local running for over a day under init.

## Facts
- autojump.zsh exists at /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh, 2973 bytes
- zsh -n reports clean (no syntax error) on autojump.zsh
- Lines 82-88: line 85 is `jo() {`; lines 82-83 are blank
- autojump.zsh is NOT sourced in ~/.zshrc or ~/.startup/.zshrc (grep returned nothing)
- zsh version 5.9 (arm64-apple-darwin26.0)
- Interactive zsh reports: autojump.zsh:85: parse error near `()` despite zsh -n being clean
- PID 21802: ssh -N -R 22223:localhost:22222 davec@pve.local, PPID 1, running ~1 day 17 hours
- Functional test (env -i zsh -ic) confirmed parse error appears in interactive shell; SHELL_OK path resolved

## Concepts
- zsh parse error
- autojump
- SSH reverse tunnel
- shell startup diagnostics
- zsh -n syntax check

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`
- `~/.zshrc`
- `~/.startup/.zshrc`

_Importance: 3 · Confidence: 1_
