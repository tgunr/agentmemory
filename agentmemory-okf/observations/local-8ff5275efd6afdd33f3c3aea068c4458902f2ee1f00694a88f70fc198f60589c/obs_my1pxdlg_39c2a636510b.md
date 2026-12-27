---
type: Error
title: himalaya CLI rejects --folder flag for envelope list
description: Attempted to list Junk/Spam folders via himalaya envelope list
resource: agentmemory://observation/obs_my1pxdlg_39c2a636510b
tags: ["himalaya CLI", "email folder listing", "error"]
timestamp: 2026-12-24T15:30:23.380267+00:00
source: agentmemory
session_id: local-8ff5275efd6afdd33f3c3aea068c4458902f2ee1f00694a88f70fc198f60589c
importance: 4
confidence: 1
---
# Summary

The himalaya CLI version installed does not support the --folder flag for envelope list, so listing messages in Junk or Spam folders failed. Need to find the correct syntax (likely a positional folder argument or different subcommand) to access non-inbox folders.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder Junk
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder '[Gmail]/Spam'
- Error: "unexpected argument '--folder' found"
- himalaya envelope list only accepts --account flag in this version

## Concepts
- himalaya CLI
- email folder listing

_Importance: 4 · Confidence: 1_
