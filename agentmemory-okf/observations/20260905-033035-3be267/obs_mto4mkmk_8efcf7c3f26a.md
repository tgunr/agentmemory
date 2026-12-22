---
type: CommandRun
title: Retrieved subprocess env sanitization code from local.py
description: Git show lines 290-365 of tools/environments/local.py from origin/main
resource: agentmemory://observation/obs_mto4mkmk_8efcf7c3f26a
tags: ["subprocess environment sanitization", "secret filtering from environment variables", "Hermes environment management", "Windows bash discovery", "commandrun"]
timestamp: 2026-09-05T08:34:17.704378+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 3
confidence: 1
---
# Summary

A terminal command extracted lines 290-365 of tools/environments/local.py from origin/main, revealing the Hermes subprocess environment sanitization logic. The code defines functions for scrubbing secrets from child process environments, distinguishing between terminal and non-terminal spawn surfaces, and discovering Windows bash locations. This is routine code inspection of environment management infrastructure.

## Facts
- Command: git show origin/main:tools/environments/local.py | sed -n '290,365p'
- Output includes _sanitize_subprocess_env, hermes_subprocess_env, build_subprocess_env, and _windows_bash_candidates functions
- _sanitize_subprocess_env filters Hermes-managed secrets from subprocess environments for background/PTY spawn path
- hermes_subprocess_env handles non-terminal spawn surface (browser, ACP/CLI executors, computer-use driver, TUI Node host) with Tier 1 always stripped and Tier 2 conditional on inherit_credentials
- build_subprocess_env is a single factory for child-process envs with scrub_secrets and inherit_profile_home options
- _windows_bash_candidates discovers bash.exe on Windows via HERMES_GIT_BASH_PATH, portable Git, Git-for-Windows, and PATH
- Workdir: /Users/davec/.hermes/hermes-agent

## Concepts
- subprocess environment sanitization
- secret filtering from environment variables
- Hermes environment management
- Windows bash discovery

## Files
- `tools/environments/local.py`

_Importance: 3 · Confidence: 1_
