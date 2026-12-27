---
type: Error
title: ImportError: _get_image_lock missing from imgtagplus.metadata
description: API probe failed while testing imgtagplus-fork server
resource: agentmemory://observation/obs_muqhi2rm_f51c06215b3b
tags: ["Python ImportError", "missing function definition", "circular import", "imgtagplus server", "error"]
timestamp: 2026-10-02T04:49:57.631790+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 6
confidence: 1
---
# Summary

An API probe script failed with EXIT=1 because imgtagplus/server.py cannot import _get_image_lock from imgtagplus.metadata. The traceback shows _tag_view calls _load_tag_state (line 342), which attempts an import from the metadata module that does not exist. This blocks the tag view endpoint and likely other server functionality.

## Facts
- Command ran: .venv/bin/python /tmp/probe_imgtag_api.py in /Users/davec/Desktop/DXF/imgtagplus-fork
- Exit code was 1; stdout was empty
- ImportError: cannot import name '_get_image_lock' from 'imgtagplus.metadata'
- Error occurred in server.py line 377 in _tag_view, calling _load_tag_state at line 342
- The failing import is inside imgtagplus/metadata.py itself
- This indicates _get_image_lock is either not defined, renamed, or there is a circular import issue

## Concepts
- Python ImportError
- missing function definition
- circular import
- imgtagplus server

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 6 · Confidence: 1_
