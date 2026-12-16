---
type: CommandRun
title: Search unread Gmail messages
description: Using himalaya envelope CLI
resource: agentmemory://observation/obs_mxpufozx_0394914d8907
tags: ["CLI email search", "himalaya envelope", "Gmail API", "commandrun"]
timestamp: 2026-12-16T08:03:22.317388+00:00
source: agentmemory
session_id: local-ce38b5e2fbff505bfeb31bd9eba3f54a23c2b4060e3127e6731c59cdfcf7b7f3
importance: 3
confidence: 1
---
# Summary

The user attempted to retrieve unread emails from the Gmail account dated after 2026-12-15 using the himalaya CLI. The command executed successfully but yielded no results, indicating no unread messages match the specified criteria.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 50 "after 2026-12-15 and flag unread"
- The search returned an empty table with no matching messages.
- Exit code: 0

## Concepts
- CLI email search
- himalaya envelope
- Gmail API

_Importance: 3 · Confidence: 1_
