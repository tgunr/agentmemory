---
type: CommandRun
title: pytest BlueBubbles gateway tests all pass
description: Ran tests/gateway/test_bluebubbles.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_ms68hyah_d783ab3f746d
tags: ["pytest", "unit testing", "BlueBubbles", "datetime deprecation", "commandrun"]
timestamp: 2026-07-29T15:23:07.090204+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 5
confidence: 1
---
# Summary

Ran the BlueBubbles gateway test suite with pytest; all 76 tests passed successfully. The only issues are 4 deprecation warnings about the use of datetime.utcnow() in bluebubbles.py line 581, which is scheduled for removal in a future Python version. No functional failures were detected.

## Facts
- 76 tests passed, 0 failed
- Execution time: 2.72s
- Exit code: 0
- 4 DeprecationWarnings for datetime.datetime.utcnow() in gateway/platforms/bluebubbles.py:581
- Warning suggests using datetime.datetime.now(datetime.UTC) instead
- Canonical command: pytest

## Concepts
- pytest
- unit testing
- BlueBubbles
- datetime deprecation

## Files
- `tests/gateway/test_bluebubbles.py`
- `gateway/platforms/bluebubbles.py`

_Importance: 5 · Confidence: 1_
