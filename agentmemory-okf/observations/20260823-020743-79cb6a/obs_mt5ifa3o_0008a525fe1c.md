---
type: CommandRun
title: Checked git checkout usage in hermes desktop launch/build paths
description: Investigated ~/.hermes/hermes-agent/hermes_cli/main.py and ~/.hermes/config.yaml for startup git operations and desktop config
resource: agentmemory://observation/obs_mt5ifa3o_0008a525fe1c
tags: ["git checkout", "desktop launch/build", "mtime versus content comparison", ".gitignore and pathspec", "desktop repo_scan_enabled config", "commandrun"]
timestamp: 2026-08-23T07:52:54.752276+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 2
confidence: 1
---
# Summary

The agent checked whether the hermes desktop launcher/build code performs a git checkout and whether the desktop config enables repository scanning. Results showed only comments and gitignore/mtime-handling logic, so there is no evidence of a startup git checkout in the desktop path.

## Facts
- Search of hermes_cli/main.py lines 6500-7300 for git, checkout, branch, and PROJECT_ROOT returned only gitignore/mtime comments and PathSpec-based .gitignore logic, not an actual git checkout in desktop launch/build functions.
- The ~/.hermes/config.yaml desktop section contains only repo_scan_enabled: false; _config_version is 38.
- Broad grep for git_checkout, git checkout, checkout, and subprocess git found comments about avoiding git checkout/pull mtime changes, content-based lockfile comparisons, and errors for not being inside a git checkout, with no evidence that hermes desktop runs git checkout at startup.
- Relevant line references include 699, 2082, 2116, 2393, 5884, 6513, 8603, and 12401 in hermes_cli/main.py.

## Concepts
- git checkout
- desktop launch/build
- mtime versus content comparison
- .gitignore and pathspec
- desktop repo_scan_enabled config

## Files
- `~/.hermes/hermes-agent/hermes_cli/main.py`
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
