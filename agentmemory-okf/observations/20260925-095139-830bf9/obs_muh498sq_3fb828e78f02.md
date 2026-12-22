---
type: CommandRun
title: Search for macOS Quick Look plugins found none
description: Ran find on standard QuickLook directories as user davec
resource: agentmemory://observation/obs_muh498sq_3fb828e78f02
tags: ["Quick Look plugins", "macOS QuickLook", "commandrun"]
timestamp: 2026-09-25T15:29:14.951730+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to locate installed macOS Quick Look generators and app extensions across system and user QuickLook directories. The search completed successfully but found zero matching files, indicating no Quick Look plugins are currently installed in the standard paths.

## Facts
- Command searched ~/Library/QuickLook, /Library/QuickLook, and /System/Library/QuickLook for *.appex and *.qlgenerator files
- Search returned empty output with exit code 0
- No Quick Look plugins were found in any of the standard locations
- Working directory was /Users/davec

## Concepts
- Quick Look plugins
- macOS QuickLook

_Importance: 2 · Confidence: 1_
