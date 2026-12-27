---
type: CommandRun
title: Kill and relaunch Hermes desktop app flagged for self-termination
description: Terminal command to restart Hermes from /Applications/Hermes.app
resource: agentmemory://observation/obs_mtdaeo0p_af9944104b1d
tags: ["process termination", "self-termination protection", "smart approval", "desktop app lifecycle", "commandrun"]
timestamp: 2026-08-28T18:30:38.614446+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A terminal command to kill and relaunch the Hermes desktop app was flagged by smart approval for self-termination concerns because it targeted a gateway process. The command received exit code 255 and only produced the initial echo output, suggesting it was interrupted before completing the kill/relaunch sequence.

## Facts
- Command attempted pkill -f "MacOS/Hermes" then relaunch via open -a "/Applications/Hermes.app"
- Command flagged as "kill hermes/gateway process (self-termination)" and auto-approved by smart approval
- Exit code 255 indicates command failure or interruption
- /Applications/Hermes.app is a symlink to the release build
- Only the first echo line appeared in output before termination

## Concepts
- process termination
- self-termination protection
- smart approval
- desktop app lifecycle

## Files
- `/Applications/Hermes.app`

_Importance: 5 · Confidence: 1_
