---
type: CommandRun
title: SSH remote command failed with exit 255
description: Remote Time Machine rsync cleanup and sparsebundle checks did not return output
resource: agentmemory://observation/obs_mxg5qhlm_5bae3f59dceb
tags: ["SSH connection failure", "rsync cleanup", "Time Machine sparsebundle", "commandrun"]
timestamp: 2026-12-09T13:21:59.962369+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

The attempted remote maintenance command did not complete successfully and produced no output. Because the SSH connection failed with exit code 255, the rsync cleanup, MachineID comparisons, and destination size checks were not confirmed.

## Facts
- Command targeted root@10.1.2.1 over SSH with BatchMode enabled.
- Intended to kill running rsync processes, compare MachineID.plist files for pro and iMacM1 sparsebundles, and report destination sizes.
- SSH command exited with status 255 after 48554 ms.
- No stdout or stderr output was returned.

## Concepts
- SSH connection failure
- rsync cleanup
- Time Machine sparsebundle

_Importance: 4 · Confidence: 1_
