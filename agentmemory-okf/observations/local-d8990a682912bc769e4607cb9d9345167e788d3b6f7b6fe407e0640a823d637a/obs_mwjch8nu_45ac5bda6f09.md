---
type: CommandRun
title: Verified pnpm 12.15.0 symlink in ~/bin
description: Terminal setup of pnpm symlink and clean-env/login-shell checks
resource: agentmemory://observation/obs_mwjch8nu_45ac5bda6f09
tags: ["pnpm version management", "symbolic links", "clean environment test", "zsh login shell", "PATH resolution", "commandrun"]
timestamp: 2026-11-16T14:14:21.908753+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 5
confidence: 1
---
# Summary

The terminal command created or updated a pnpm symlink in ~/bin pointing to the pnpm 12.15.0 darwin-arm64 tool binary, then verified execution with a minimal environment and a zsh login shell. Both checks resolved pnpm to 12.15.0, confirming the symlink is reachable through PATH and login-shell configuration.

## Facts
- Created or updated symlink /Users/davec/bin/pnpm to target /Users/davec/.hermes/tools/pnpm-12.15.0-darwin-arm64/pnpm using ln -sfn.
- ls -ld reported /Users/davec/bin as a symlink with target usr/bin.
- Clean-environment test using env -i with HOME set and PATH /usr/bin:/bin:/Users/davec/bin returned pnpm version 12.15.0.
- zsh login-shell test resolved which pnpm to /Users/davec/bin/pnpm and pnpm -v returned 12.15.0.
- zsh login-shell output included informational message SSH tunnel is running PID 5283 before the pnpm resolution.
- Command exited with code 0 and no error; it was flagged as a shell command via -c/-lc and auto-approved by a previously saved always approval.

## Concepts
- pnpm version management
- symbolic links
- clean environment test
- zsh login shell
- PATH resolution

## Files
- `/Users/davec/bin`
- `/Users/davec/bin/pnpm`
- `/Users/davec/.hermes/tools/pnpm-12.15.0-darwin-arm64/pnpm`

_Importance: 5 · Confidence: 1_
