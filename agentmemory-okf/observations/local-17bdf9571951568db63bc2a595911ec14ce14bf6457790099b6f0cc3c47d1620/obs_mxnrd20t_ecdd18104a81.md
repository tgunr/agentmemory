---
type: file_edit
title: Refactor DXF curve counting logic
description: Updating dxf_complexity.py to use ezdxf.path.Command for more robust curve detection
resource: agentmemory://observation/obs_mxnrd20t_ecdd18104a81
tags: ["ezdxf", "DXF path processing", "best-effort error handling", "Refactoring", "file_edit"]
timestamp: 2026-12-14T21:01:48.029185+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 5
confidence: 1
---
# Summary

The previous method of counting curves relied on a specific attribute check that was potentially unreliable. The new implementation uses the official ezdxf command API to iterate through path commands, providing a more accurate count of curved segments.

## Facts
- Replaced legacy attribute check on `p.command_codes` with an iteration over `p.commands()`.
- Uses `ezdxf.path.Command.CURVE3_TO` and `Command.CURVE4_TO` for identification.
- Implemented a try-except block for best-effort curve counting to avoid breaking on incompatible path objects.
- Added `noqa: BLE001` to suppress linting warnings regarding the broad exception.

## Concepts
- ezdxf
- DXF path processing
- best-effort error handling
- Refactoring

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_f54812bc/dxf_complexity.py`

_Importance: 5 · Confidence: 1_
