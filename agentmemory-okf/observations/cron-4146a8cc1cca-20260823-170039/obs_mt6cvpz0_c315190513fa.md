---
type: Error
title: Mail accounts retrieval failed
description: Attempted to list mail accounts via AppleScript
resource: agentmemory://observation/obs_mt6cvpz0_c315190513fa
tags: ["AppleScript", "AppleEvent timeout", "macOS automation", "osascript", "error"]
timestamp: 2026-08-23T22:05:30.297713+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_170039
importance: 3
confidence: 1
---
# Summary

The attempt to fetch mail accounts using the Apple MCP failed because the AppleScript execution timed out. This indicates that the Mail application is either unresponsive or taking too long to return the list of accounts.

## Facts
- Operation "accounts" triggered an AppleScript command via osascript
- Error: AppleEvent timed out (-1712)
- The error occurred while iterating through Mail application accounts

## Concepts
- AppleScript
- AppleEvent timeout
- macOS automation
- osascript

_Importance: 3 · Confidence: 1_
