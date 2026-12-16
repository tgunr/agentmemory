---
type: CommandRun
title: Search macOS QuickLook system logs
description: Investigating QuickLook thumbnailing and UI errors
resource: agentmemory://observation/obs_mucwcjni_987b7e510fc5
tags: ["macOS QuickLook", "syslog", "thumbnail extensions", "content type identifier", "commandrun"]
timestamp: 2026-09-22T16:36:47.353062+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

The user ran a system log query to diagnose issues with the macOS QuickLook subsystem. The results indicate an error related to invalid content type identifiers within thumbnail extensions.

## Facts
- Command searched for subsystems: com.apple.quicklook.ThumbnailsAgent, com.apple.quicklook.ui, com.apple.quicklook
- Command searched for keywords: "MakerLook", "prohibited"
- Log output identified an error: [com.apple.quicklook:thumbnails.extensions] Invalid content type identifier

## Concepts
- macOS QuickLook
- syslog
- thumbnail extensions
- content type identifier

_Importance: 5 · Confidence: 1_
