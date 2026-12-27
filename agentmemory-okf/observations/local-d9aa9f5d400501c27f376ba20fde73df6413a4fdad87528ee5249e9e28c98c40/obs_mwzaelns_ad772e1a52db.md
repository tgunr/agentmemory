---
type: CommandRun
title: Create macOS Automator Quick Action Info.plist
description: Building Categorize Panel.workflow bundle structure under ~/Library/Services
resource: agentmemory://observation/obs_mwzaelns_ad772e1a52db
tags: ["macOS Automator Quick Action", "NSServices plist", "runWorkflowAsService", "Finder service", "workflow bundle", "commandrun"]
timestamp: 2026-11-27T18:00:38.440623+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A terminal command scaffolded a macOS Automator Quick Action workflow bundle and wrote its Info.plist so the "Categorize Panel" service appears in Finder for files/folders. This succeeded and establishes the service entry point needed before the workflow action itself is implemented.

## Facts
- Created directory $HOME/Library/Services/Categorize Panel.workflow/Contents for a macOS Automator Quick Action bundle
- Wrote Info.plist defining NSServices with NSMenuItem default "Categorize Panel"
- NSMessage set to "runWorkflowAsService"
- NSRequiredContext restricts the service to com.apple.finder (Finder)
- NSSendFileTypes includes "public.item", enabling files/folders to be passed to the Quick Action
- Command exited with code 0 and output "Info.plist written"

## Concepts
- macOS Automator Quick Action
- NSServices plist
- runWorkflowAsService
- Finder service
- workflow bundle

## Files
- `$HOME/Library/Services/Categorize Panel.workflow/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
