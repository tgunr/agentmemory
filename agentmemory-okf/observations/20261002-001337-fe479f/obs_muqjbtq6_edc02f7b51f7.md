---
type: file_edit
title: Replace shutil.copy with byte-based copy to avoid Samba deadlock
description: Post-tool-call patch to /tmp/e2e_fixtures.py
resource: agentmemory://observation/obs_muqjbtq6_edc02f7b51f7
tags: ["file copy workaround", "Samba mount", "OSError [Errno 11] Resource deadlock avoided", "e2e_fixtures.py", "file_edit"]
timestamp: 2026-10-02T05:41:05.211716+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Patched e2e_fixtures.py to copy a real DXF file via read_bytes/write_bytes instead of shutil.copy, because the source lives on a Samba mount where shutil.copy triggers an OSError [Errno 11] Resource deadlock avoided. Lint passed after the change.

## Facts
- Replaced shutil.copy(real[0], FIX / "real_colorized.dxf") with (FIX / "real_colorized.dxf").write_bytes(real[0].read_bytes())
- Reason: shutil.copy raises OSError [Errno 11] Resource deadlock avoided on the Samba-mounted /Users/davec/Desktop/DXF/dxf-out directory
- File resolved path: /private/tmp/e2e_fixtures.py
- Lint status after edit: ok
- Timestamp: 2026-10-02T05:41:05.211716+00:00

## Concepts
- file copy workaround
- Samba mount
- OSError [Errno 11] Resource deadlock avoided
- e2e_fixtures.py

## Files
- `/private/tmp/e2e_fixtures.py`

_Importance: 5 · Confidence: 1_
