---
type: CommandRun
title: Hermes binary detection on pro.local and pve via SSH
description: BatchMode SSH login-shell checks on macOS and Linux hosts
resource: agentmemory://observation/obs_mtda68po_2e25aba02d94
tags: ["SSH remote command execution", "hermes binary detection", "pyenv shims", "login shell profile debugging", "commandrun"]
timestamp: 2026-08-28T18:24:05.524571+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran SSH BatchMode commands to locate the hermes binary in login shells on pro.local (macOS) and pve (10.1.2.1, Linux). Both hosts report hermes executable via ~/.local/bin and a venv path, despite shell startup errors: pro.local has a missing env file sourced in .bashrc/.bash_profile, and pve has .bashrc syntax errors in OSTYPE conditionals. pyenv shims are present in pro.local's PATH.

## Facts
- pro.local (macOS): hermes found at ~/.local/bin/hermes and ~/.hermes/hermes-agent/venv/bin/hermes; both local-bin OK and venv OK
- pro.local PATH contains pyenv entries: /Users/davec/.pyenv/shims, /Users/davec/.pyenv/bin, /Users/davec/.pyenv/plugins/pyenv-virtualenv/shims
- pro.local .bashrc line 651 and .bash_profile line 143 error: /Users/davec/.local/share/../bin/env: No such file or directory
- pve (10.1.2.1, Linux): hermes found at /home/davec/.local/share/../bin/hermes; local-bin OK and venv OK; uname -s = Linux
- pve .bashrc has syntax errors at lines 676 and 684 involving OSTYPE conditional with unexpected token `(`
- Both SSH commands exited with code 0 and produced hermes detection output

## Concepts
- SSH remote command execution
- hermes binary detection
- pyenv shims
- login shell profile debugging

_Importance: 4 · Confidence: 1_
