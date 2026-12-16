---
type: CommandRun
title: Search Gmail inbox via himalaya
description: Running envelope search for specific subject
resource: agentmemory://observation/obs_mxox13wq_59fae8d360a6
tags: ["CLI email client", "himalaya", "Gmail search", "commandrun"]
timestamp: 2026-12-15T16:28:14.474948+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to search for emails with the subject "mail test" in the Gmail INBOX using the himalaya CLI. The command executed successfully but returned no matching results.

## Facts
- Command used: himalaya envelope search --account gmail -m INBOX 'subject "mail test"'
- The search returned an empty table with no matching emails found
- Command was piped through head -15 to limit output

## Concepts
- CLI email client
- himalaya
- Gmail search

_Importance: 3 · Confidence: 1_
