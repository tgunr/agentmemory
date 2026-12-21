---
type: CommandRun
title: Himalaya envelope list for spam/trash folders returned empty
description: Terminal command checked default and gmail accounts for Junk, Spam, [Gmail]/Spam, and Trash folders
resource: agentmemory://observation/obs_mxwnr4jr_64ac4f489c28
tags: ["himalaya CLI", "email envelope list", "spam folder cleanup", "commandrun"]
timestamp: 2026-12-21T02:30:41.607952+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 2
confidence: 1
---
# Summary

A shell loop queried himalaya for envelope listings across two email accounts and four spam/trash folders, but returned no output despite a successful exit code, indicating no matching messages were found or no mail was available. The command completed in 253ms without errors.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list with -s 8 for accounts default and gmail
- Folders checked: Junk, Spam, "[Gmail]/Spam", Trash
- Tool output was empty string with exit code 0 and no error
- Command duration was 253ms, status ok, no error message

## Concepts
- himalaya CLI
- email envelope list
- spam folder cleanup

_Importance: 2 · Confidence: 1_
