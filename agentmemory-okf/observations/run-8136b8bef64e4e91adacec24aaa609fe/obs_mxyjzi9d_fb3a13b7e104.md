---
type: CommandRun
title: Check PopClip ask-hermes extension on pro.local and mini.local
description: Remote SSH inspection of PopClip extension directories and processes
resource: agentmemory://observation/obs_mxyjzi9d_fb3a13b7e104
tags: ["PopClip extension", "SSH remote inspection", "commandrun"]
timestamp: 2026-12-22T10:20:46.513719+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 5
confidence: 1
---
# Summary

The remote inspection showed that mini.local has the ask-hermes PopClip extension installed and PopClip is running, while pro.local has neither the extension nor a running PopClip process.

## Facts
- pro.local has no matching PopClip extension directories for Hermes or hermes.
- pro.local does not have the ask-hermes extension installed.
- pro.local has no running PopClip process.
- mini.local has an installed ask-hermes extension with Config.plist.
- mini.local has PopClip running from /Applications/Setapp/PopClip.app.

## Concepts
- PopClip extension
- SSH remote inspection

_Importance: 5 · Confidence: 1_
