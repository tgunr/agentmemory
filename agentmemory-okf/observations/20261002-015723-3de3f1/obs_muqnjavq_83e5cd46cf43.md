---
type: CommandRun
title: Quarantine Python site-packages
description: Moving existing site-packages to a backup directory to resolve dependency conflicts
resource: agentmemory://observation/obs_muqnjavq_83e5cd46cf43
tags: ["dependency conflict", "quarantine", "site-packages", "pyenv", "pip dependency resolution", "commandrun"]
timestamp: 2026-10-02T07:38:52.500136+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 7
confidence: 1
---
# Summary

The agent performed a "quarantine" of the existing Python 3.13.2 site-packages by moving them to a backup folder instead of deleting them. This was done to address significant version mismatches in the global environment and provides a reversible path if the migration fails.

## Facts
- The global site-packages directory at ~/.pyenv/versions/3.13.2/lib/python3.13/site-packages was 2.5G.
- Detected dependency conflicts: matrix-client requires urllib3~=1.21 (found 2.7.0); mcp-client-for-ollama requires mcp~=1.12.4 (found 2.0.0) and rich~=14.1.0 (found 14.3.3).
- Successfully moved site-packages to ~/python-backup-20261002/quarantine-site-packages.
- The global environment is now empty (0 packages) and pip is temporarily unavailable until re-installed.

## Concepts
- dependency conflict
- quarantine
- site-packages
- pyenv
- pip dependency resolution

## Files
- `~/.pyenv/versions/3.13.2/lib/python3.13/site-packages`
- `~/python-backup-20261002/quarantine-site-packages`

_Importance: 7 · Confidence: 1_
