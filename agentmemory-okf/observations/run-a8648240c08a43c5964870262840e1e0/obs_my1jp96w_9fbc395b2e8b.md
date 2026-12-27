---
type: CommandRun
title: Cache scan flags sandbox and policy violations in pruned run files
description: Post-tool-call observation for task run_a8648240c08a43c5964870262840e1e0
resource: agentmemory://observation/obs_my1jp96w_9fbc395b2e8b
tags: ["macOS sandbox", "kTCCServiceSystemPolicy", "cache scanning", "heredoc script", "commandrun"]
timestamp: 2026-12-24T12:36:06.728381+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A python3 heredoc script scanned pruned JSON cache files for sandbox, TCC policy, media localization, and volume path keywords. It found 48 matching files across multiple categories, indicating sandbox denials, kTCCServiceSystemPolicy references, download file specs, and /Volumes/alpha references in cached terminal outputs. The command was auto-approved under a previously saved 'always' approval rule.

## Facts
- Python3 heredoc script scanned JSON cache files matching run_a8648240c08a43c5964870262840e1e0_20261224T121722Z_*.json in ~/.hermes/cache/pruned/
- Searched keywords: deny, Sandbox, Media.localized, /Volumes/alpha, errno, permErr, downloadFileSpec, kTCCServiceSystemPolicy
- 48 files matched at least one keyword; Media.localized, downloadFileSpec, /Volumes/alpha, kTCCServiceSystemPolicy, Sandbox, and deny were all found
- Command ran in 321ms with exit code 0 and no errors
- Command was flagged for heredoc script execution and auto-approved via a saved 'always' approval rule

## Concepts
- macOS sandbox
- kTCCServiceSystemPolicy
- cache scanning
- heredoc script

## Files
- `~/.hermes/cache/pruned/`

_Importance: 5 · Confidence: 1_
