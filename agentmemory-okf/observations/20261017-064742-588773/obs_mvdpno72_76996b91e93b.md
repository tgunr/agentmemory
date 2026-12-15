---
type: CommandRun
title: Search for snapshot cleanup logic in syncoid-runner
description: SSH command to grep specific strings in /usr/local/bin/syncoid-runner on pve.root
resource: agentmemory://observation/obs_mvdpno72_76996b91e93b
tags: ["shell scripting", "snapshot cleanup", "syncoid", "control flow", "commandrun"]
timestamp: 2026-10-18T10:56:57.659386+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

The user executed a remote grep via SSH to locate the exit points and success messages related to snapshot cleanup within the syncoid-runner script. This helps identify the control flow and termination points of the cleanup process.

## Facts
- Command targeted the string "Snapshot cleanup completed" and the "return" statement in /usr/local/bin/syncoid-runner
- Matches found at lines 694, 716, 725, 741, and 824
- Line 824 contains a comment: "# Exit after verification"

## Concepts
- shell scripting
- snapshot cleanup
- syncoid
- control flow

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 4 · Confidence: 1_
