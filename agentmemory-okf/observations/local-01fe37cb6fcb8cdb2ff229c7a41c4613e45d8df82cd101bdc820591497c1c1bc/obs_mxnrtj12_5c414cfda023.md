---
type: file_edit
title: Fix ezdxf path command comparison
description: Correctly identifying curved path elements in dxf_complexity.py
resource: agentmemory://observation/obs_mxnrtj12_5c414cfda023
tags: ["ezdxf", "path commands", "enum comparison", "file_edit"]
timestamp: 2026-12-14T21:14:36.566820+00:00
source: agentmemory
session_id: local-01fe37cb6fcb8cdb2ff229c7a41c4613e45d8df82cd101bdc820591497c1c1bc
importance: 5
confidence: 1
---
# Summary

The patch fixes a logic error in how ezdxf path commands are identified. Instead of comparing the command object itself to the enum, it now extracts the .type attribute, ensuring curved elements are correctly counted.

## Facts
- The previous implementation compared the command object directly to the enum.
- The fix uses getattr(cmd, "type", cmd) to correctly access the Command enum type.
- The code handles CURVE3_TO and CURVE4_TO command types.

## Concepts
- ezdxf
- path commands
- enum comparison

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_f54812bc/dxf_complexity.py`

_Importance: 5 · Confidence: 1_
