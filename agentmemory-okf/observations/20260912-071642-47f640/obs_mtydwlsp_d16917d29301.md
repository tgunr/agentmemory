---
type: CommandRun
title: Investigate Hermes application support and preferences
description: Searching for Hermes-related directories and configuration files
resource: agentmemory://observation/obs_mtydwlsp_d16917d29301
tags: ["macOS file system", "Application Support", "macOS Preferences", "Hermes", "commandrun"]
timestamp: 2026-09-12T12:51:44.080656+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The agent executed a diagnostic command to identify where the Hermes application stores its support files and user preferences. This is part of an investigation into the application's local filesystem footprint.

## Facts
- Command attempted to locate directories matching "Hermes" in ~/Library/Application Support/
- Command attempted to locate preference files matching "hermes" in ~/Library/Preferences/
- Results were redirected to /tmp/ku_appsup.txt

## Concepts
- macOS file system
- Application Support
- macOS Preferences
- Hermes

## Files
- `/tmp/ku_appsup.txt`

_Importance: 3 · Confidence: 1_
