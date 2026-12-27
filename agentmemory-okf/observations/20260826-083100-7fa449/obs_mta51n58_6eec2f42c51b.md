---
type: file_edit
title: Rename error message in mini-restore.sh from resume-mini to mini-restore
description: Consistency fix in host guard error string
resource: agentmemory://observation/obs_mta51n58_6eec2f42c51b
tags: ["shell script", "rename consistency", "file_edit"]
timestamp: 2026-08-26T13:37:14.346089+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

A one-line text correction updated the refusal error message to match the script's actual name (mini-restore), fixing a stale reference to the old "resume-mini" name. No behavioral change.

## Facts
- File: /Users/davec/.hermes/scripts/mini-restore.sh
- Changed error message from "resume-mini only runs on mini.local" to "mini-restore only runs on mini.local"
- Host guard case statement still requires hostname matching *mini*

## Concepts
- shell script
- rename consistency

## Files
- `/Users/davec/.hermes/scripts/mini-restore.sh`

_Importance: 2 · Confidence: 1_
