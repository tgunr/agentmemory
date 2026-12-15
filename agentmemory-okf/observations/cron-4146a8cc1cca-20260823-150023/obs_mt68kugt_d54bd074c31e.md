---
type: Error
title: Mail account retrieval timeout
description: Attempting to list mail accounts via AppleScript
resource: agentmemory://observation/obs_mt68kugt_d54bd074c31e
tags: ["AppleScript", "AppleEvent timeout", "macOS automation", "osascript", "error"]
timestamp: 2026-08-23T20:05:04.434735+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_150023
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve a list of email accounts using AppleScript through the Mail MCP failed due to a timeout error. This indicates that the Mail application is unresponsive or taking too long to process the requested AppleEvent.

## Facts
- Operation 'accounts' via mcp__apple_mcp__mail failed
- Error: AppleEvent timed out (-1712)
- The error occurred during execution of osascript targeting the Mail application

## Concepts
- AppleScript
- AppleEvent timeout
- macOS automation
- osascript

_Importance: 3 · Confidence: 1_
