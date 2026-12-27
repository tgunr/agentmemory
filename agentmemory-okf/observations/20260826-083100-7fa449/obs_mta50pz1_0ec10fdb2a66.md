---
type: file_edit
title: Rename "suspend-mini" to "mini-suspend" in error message
description: Consistency fix in mini-suspend.sh
resource: agentmemory://observation/obs_mta50pz1_0ec10fdb2a66
tags: ["shell script", "host guard", "naming consistency", "file_edit"]
timestamp: 2026-08-26T13:36:31.355674+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

A single-line text replacement updated the host-guard error message in mini-suspend.sh to use the script's actual name ("mini-suspend") instead of the stale "suspend-mini" label, improving consistency for users who trigger the guard on a non-mini host.

## Facts
- File edited: /Users/davec/.hermes/scripts/mini-suspend.sh
- Changed error message from "suspend-mini only runs on mini.local" to "mini-suspend only runs on mini.local"
- Matches the script's filename mini-suspend.sh

## Concepts
- shell script
- host guard
- naming consistency

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 2 · Confidence: 1_
