---
type: CommandRun
title: List macOS Apple Mail directories via terminal
description: Ran ls to discover Mail V10 store and UUID mail folders
resource: agentmemory://observation/obs_mxy6erom_0ef1e4c85c2e
tags: ["macOS Mail directory structure", "~/Library/Mail", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T04:00:43.942962+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 2
confidence: 1
---
# Summary

A terminal command was run to enumerate Apple Mail directories on macOS. It successfully located the V10 mail store, several UUID-named message containers, and the MailData directory under /Users/davec/Library/Mail, confirming the local mail archive structure is accessible.

## Facts
- Command: ls -d ~/Library/Mail/V* 2&>1; ls ~/Library/Mail/V*/ 2&>1
- Found mail store at /Users/davec/Library/Mail/V10
- Discovered UUID mail folders: 30012714-CFA4-4EDA-8F29-6F30C6EA5717, 5C7C2487-79E5-4187-8B9E-45F2474ACD4A, 93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54, C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
- MailData directory present under V10
- Command exited 0 in 139ms with no error

## Concepts
- macOS Mail directory structure
- ~/Library/Mail
- terminal command execution

## Files
- `/Users/davec/Library/Mail/V10`

_Importance: 2 · Confidence: 1_
