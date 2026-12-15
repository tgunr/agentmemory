---
type: CommandRun
title: Check agentmemory version
description: Running grep on package.json to determine installed version
resource: agentmemory://observation/obs_mxnnp7ke_d8d2bb8a14ae
tags: ["package versioning", "npm package", "Homebrew node modules", "commandrun"]
timestamp: 2026-12-14T19:19:16.622499+00:00
source: agentmemory
session_id: local-7a6623d7cf999611058af9304ee88a8e2a513f1c4e6d4a144d58c838fa951ba6
importance: 2
confidence: 0.9
---
# Summary

The agent executed a terminal command to retrieve the specific version number of the @agentmemory package installed via Homebrew. This information is necessary to ensure compatibility or troubleshoot version-specific issues.

## Facts
- The command used was grep -m1 '"version"' /opt/homebrew/lib/node_modules/@agentmemory/agentmemory/package.json
- The installed version of @agentmemory/agentmemory is 0.9.21

## Concepts
- package versioning
- npm package
- Homebrew node modules

## Files
- `/opt/homebrew/lib/node_modules/@agentmemory/agentmemory/package.json`

_Importance: 2 · Confidence: 0.9_
