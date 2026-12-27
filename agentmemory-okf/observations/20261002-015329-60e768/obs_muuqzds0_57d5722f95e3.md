---
type: CommandRun
title: Checked skill paths and Python interpreter variants
description: Confirmed skill directories are real directories and compared login/interactive Python resolution
resource: agentmemory://observation/obs_muuqzds0_57d5722f95e3
tags: ["environment PATH", "Python version", "Hermes skills", "commandrun"]
timestamp: 2026-10-05T04:26:26.301397+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 2
confidence: 1
---
# Summary

The command verified that the inspected Hermes skill directories are source copies rather than symlinks. It also documented environment-specific Python interpreter differences without changing configuration.

## Facts
- The three inspected skill directories are not symlinks and resolve to real paths under /Users/davec/.hermes/skills.
- zsh login shell resolves python3 to /usr/bin/python3 (Python 3.9.6).
- bash login shell resolves python3 to /Users/davec/.pyenv/shims/python3 (Python 3.13.2).
- zsh interactive default resolves python3 to /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 (Python 3.14.7).

## Concepts
- environment PATH
- Python version
- Hermes skills

_Importance: 2 · Confidence: 1_
