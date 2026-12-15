---
type: CommandRun
title: Compare clean vs real rc configurations
description: Running optdiff.sh to identify discrepancies in shell rc files
resource: agentmemory://observation/obs_muuuzvyg_f813cc02a1c3
tags: ["zsh configuration", "shell rc diff", "SSH tunnel", "macOS environment", "commandrun"]
timestamp: 2026-10-05T06:18:48.326813+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

The user executed a diff script to compare a clean shell environment against the current real environment. The results show significant differences in ZSH feature toggles and reveal an existing SSH tunnel process.

## Facts
- The real rc configuration contains additional network interfaces (127.51.68.120, 10.1.2.7, 192.168.88.7).
- System reports an existing SSH tunnel is running (PID: 19834).
- Multiple ZSH configuration mismatches found: combiningchars, extendedhistory, histignorealldups, histnofunctions, incappendhistory, interactivecomments, and promptsubst are all set to 'on' in the real rc but 'off' in the clean rc.
- OS version is macOS 27.0 (Build 26A428).

## Concepts
- zsh configuration
- shell rc diff
- SSH tunnel
- macOS environment

## Files
- `/tmp/hermes-verify-aj/optdiff.sh`

_Importance: 5 · Confidence: 1_
