---
type: CommandRun
title: Check pnpm availability and repo node_modules install
description: Diagnostic shell command in ~/.hermes/hermes-agent checking pnpm setup
resource: agentmemory://observation/obs_mwjcgzck_7d53f387dfd7
tags: ["pnpm installation", "PATH configuration", "zsh login shell", "node_modules dependency check", "shell startup configuration", "commandrun"]
timestamp: 2026-11-16T14:14:09.899072+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 4
confidence: 1
---
# Summary

The agent diagnosed why pnpm wasn't usable: shell rc files contain no pnpm configuration and pnpm is absent from the login-shell PATH. It also confirmed dependencies are already installed in both the root and apps/desktop node_modules, so pnpm would need to be installed or its bin directory added to PATH.

## Facts
- No references to "pnpm" found in ~/.zshrc, ~/.zprofile, ~/.zshenv, or ~/.profile.
- In a login shell (zsh -lic), `which pnpm` returns "pnpm not found".
- Login-shell PATH includes /Users/davec/.local/bin, /opt/homebrew/bin, /opt/homebrew/sbin, /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin, /Users/davec/.pyenv/bin, /usr/local/bin, and other tool dirs; pnpm is not on it.
- Login shell output also shows SSH tunnel warnings/info (tunnel running, PID 5283) from shell startup.
- Both `node_modules` and `apps/desktop/node_modules` already exist in the repo.
- Command exit code 0; working directory was /Users/davec/.hermes/hermes-agent; auto-approved by a saved "always" approval for shell -c/-lc commands.

## Concepts
- pnpm installation
- PATH configuration
- zsh login shell
- node_modules dependency check
- shell startup configuration

## Files
- `/Users/davec/.hermes/hermes-agent/node_modules`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/node_modules`
- `~/.zshrc`
- `~/.zprofile`
- `~/.zshenv`
- `~/.profile`

_Importance: 4 · Confidence: 1_
