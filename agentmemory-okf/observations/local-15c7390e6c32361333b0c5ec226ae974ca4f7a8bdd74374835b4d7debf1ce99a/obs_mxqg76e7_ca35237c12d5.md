---
type: CommandRun
title: Deploy and verify reveal-in-finder script
description: Local and remote installation of utility script
resource: agentmemory://observation/obs_mxqg76e7_ca35237c12d5
tags: ["SSH remote deployment", "CLI utility deployment", "dry-run validation", "Python py_compile", "commandrun"]
timestamp: 2026-12-16T18:12:36.511098+00:00
source: agentmemory
session_id: local-15c7390e6c32361333b0c5ec226ae974ca4f7a8bdd74374835b4d7debf1ce99a
importance: 5
confidence: 1
---
# Summary

The tool deployed a Python utility for revealing files in Finder both locally and on a remote machine. A dry-run execution was performed to ensure the script correctly identifies directory paths and returns valid JSON output.

## Facts
- Installed reveal_in_finder_fixed.py to ~/.local/bin/reveal-in-finder locally
- Deployed the same script to remote host 192.168.88.128 via SSH
- Verified script functionality with a dry-run command: 'Art_Nouveau' --dry-run --json
- Dry run output confirmed path resolution: /Volumes/design/Laser/Panels/Categories/Art_Nouveau

## Concepts
- SSH remote deployment
- CLI utility deployment
- dry-run validation
- Python py_compile

## Files
- `~/.local/bin/reveal-in-finder`
- `/tmp/hermes-verify-reveal/work/reveal_in_finder_fixed.py`

_Importance: 5 · Confidence: 1_
