---
type: CommandRun
title: List Mail Envelope Index and Directory Contents
description: Investigating macOS Mail V10 directory structure
resource: agentmemory://observation/obs_mxof772o_aaee15118be0
tags: ["macOS Mail directory structure", "Envelope Index", "file system discovery", "commandrun"]
timestamp: 2026-12-15T08:09:05.424448+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 3
confidence: 1
---
# Summary

The user attempted to locate the Mail 'Envelope Index' file using a wildcard pattern. The command failed to find the specific index file but revealed the existing directory structure within the Mail V10 folder.

## Facts
- The pattern ~/Library/Mail/V10/"Envelope Index"* did not match any files.
- ~/Library/Mail/V10/ contains several UUID-named directories and a 'MailData' directory.
- Directories found include 30012714-CFA4-4EDA-8F29-6F30C6EA5717, 5C7C2487-79E5-4187-8B9E-45F2474ACD4A, 93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54, and C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F.

## Concepts
- macOS Mail directory structure
- Envelope Index
- file system discovery

## Files
- `~/Library/Mail/V10/`

_Importance: 3 · Confidence: 1_
