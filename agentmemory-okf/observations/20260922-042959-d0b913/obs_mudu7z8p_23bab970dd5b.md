---
type: CommandRun
title: Inspect macos bundle release channel handling
description: grep on openwarp/script/macos/bundle shows 990 lines and RELEASE_CHANNEL logic
resource: agentmemory://observation/obs_mudu7z8p_23bab970dd5b
tags: ["shell script release channel", "bash conditional branching", "commandrun"]
timestamp: 2026-09-23T08:25:01.224109+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Ran grep via hermes_tools terminal on the openwarp macos bundle script to count lines and locate RELEASE_CHANNEL usage. The script is 990 lines long and contains release channel logic for "local" and "dev" modes, with the channel passed as a positional argument at line 305.

## Facts
- File /Users/davec/Work/openwarp/script/macos/bundle has 990 lines
- Line 216 sets RELEASE_CHANNEL="dev"
- Line 305 accepts RELEASE_CHANNEL as $2 positional argument
- Lines 364, 390, 400 branch on RELEASE_CHANNEL values "local" and "dev"

## Concepts
- shell script release channel
- bash conditional branching

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 4 · Confidence: 1_
