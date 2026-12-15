---
type: Error
title: Python ModuleNotFoundError: ezdxf
description: Running test_catalog.py failed due to missing dependency
resource: agentmemory://observation/obs_mxnq7i6z_74950a2de550
tags: ["ModuleNotFoundError", "Python dependency management", "ezdxf", "virtual environment", "error"]
timestamp: 2026-12-14T20:29:29.435232+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

An attempt to run a cost catalog test script failed because the 'ezdxf' library is not installed in the current Python environment. This suggests either a missing dependency or the use of the wrong Python interpreter/virtual environment.

## Facts
- Command: cd /Users/davec/Desktop/DXF && PYTHONPATH=/Users/davec/Desktop/DXF python3 cost/test_catalog.py
- Error: ModuleNotFoundError: No module named 'ezdxf'
- The error occurs in cost/complexity.py at line 25

## Concepts
- ModuleNotFoundError
- Python dependency management
- ezdxf
- virtual environment

## Files
- `/Users/davec/Desktop/DXF/cost/test_catalog.py`
- `/Users/davec/Desktop/DXF/cost/complexity.py`
- `/Users/davec/Desktop/DXF/cost/__init__.py`

_Importance: 5 · Confidence: 1_
