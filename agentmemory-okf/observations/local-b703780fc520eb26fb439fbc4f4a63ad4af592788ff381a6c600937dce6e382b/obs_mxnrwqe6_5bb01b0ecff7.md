---
type: Error
title: kanban_complete failed due to live worker claim
description: Attempt to complete task t_f54812bc refused
resource: agentmemory://observation/obs_mxnrwqe6_5bb01b0ecff7
tags: ["worker ownership", "task locking", "ezdxf", "kanban management", "error"]
timestamp: 2026-12-14T21:17:06.078274+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

The attempt to mark task t_f54812bc as complete failed because the system detects an active worker claim. The user was advised to use a force flag or provide worker ownership credentials to bypass the lock.

## Facts
- Task t_f54812bc is currently under a live worker claim.
- The error requires either passing expected_run_id or using force=True to override.
- Complexity tool was developed at /Users/davec/Desktop/DXF/cost/complexity.py.
- Worker crash was caused by missing ezdxf in the default Python environment.
- Code is functional within the imgtagplus/.venv environment.

## Concepts
- worker ownership
- task locking
- ezdxf
- kanban management

## Files
- `/Users/davec/Desktop/DXF/cost/complexity.py`

_Importance: 5 · Confidence: 1_
