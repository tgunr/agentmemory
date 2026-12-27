---
type: Error
title: SSH diagnostic command to mini.local failed with zsh parse error
description: Terminal command exited 1 after 667ms; directory listing worked but echo === broke parsing
resource: agentmemory://observation/obs_my1h1wge_9594016f2dc9
tags: ["SSH remote execution", "shell quoting", "zsh parsing error", "error"]
timestamp: 2026-12-24T11:21:57.902022+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A diagnostic SSH command to mini.local failed with exit code 1 after 667ms. The remote directory listing succeeded, showing Music library subdirectories, but the shell failed on `echo ===` with "zsh:1: == not found", preventing the write permission test and extended attribute inspection from running. The failure indicates a shell quoting or parsing issue in the remote command string.

## Facts
- Command ran via SSH to mini.local targeting ~/Music/Music/Media.localized
- Exit code 1, duration 667ms, task ID run_a8648240c08a43c5964870262840e1e0
- Error message: "zsh:1: == not found" caused by echo === parsing failure
- Partial output showed Apple Music, Automatically Add to Music.localized, and Music directories exist
- Write test (.hermes_write_test) and xattr check did not execute due to early shell failure

## Concepts
- SSH remote execution
- shell quoting
- zsh parsing error

## Files
- `~/Music/Music/Media.localized`

_Importance: 3 · Confidence: 1_
