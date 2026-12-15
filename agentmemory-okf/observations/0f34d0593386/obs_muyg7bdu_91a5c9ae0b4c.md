---
type: CommandRun
title: Diagnostic of Ollama log directory and symlinks
description: Investigating potential file system or permission issues with Ollama logs
resource: agentmemory://observation/obs_muyg7bdu_91a5c9ae0b4c
tags: ["symlinks", "SMB mount", "file redirection", "smbfs", "commandrun"]
timestamp: 2026-10-07T18:35:45.371985+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic suite to check if symlinks and remote filesystem permissions (SMB) affect Ollama's ability to write logs. Results show the logs directory is a symlink to a Samba mount, and manual redirection to that path via bash succeeds.

## Facts
- ~/.ollama/logs is a symlink to /Volumes/AI/ollama/.ollama/logs/
- /Volumes/ai is a Samba share (smbfs) mounted from //davec@SAMBA/ai
- Direct file redirection to the symlinked path works (exit code 0)
- Ollama client version is 0.35.0

## Concepts
- symlinks
- SMB mount
- file redirection
- smbfs

## Files
- `~/.ollama/logs`
- `/Volumes/AI/ollama/.ollama/logs/`

_Importance: 5 · Confidence: 1_
