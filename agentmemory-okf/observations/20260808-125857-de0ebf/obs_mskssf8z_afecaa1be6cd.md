---
type: file_edit
title: Compute optimum button now calls _on_lens_compute via lambda with apply_override=True
description: perforated_mask_app.py line ~384
resource: agentmemory://observation/obs_mskssf8z_afecaa1be6cd
tags: ["Tkinter Button command lambda binding", "Pyright reportCallIssue", "method signature mismatch", "file_edit"]
timestamp: 2026-08-08T19:59:54.409390+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 5
confidence: 1
---
# Summary

A patch changed the "Compute optimum" button's command to invoke `_on_lens_compute` through a lambda passing `apply_override=True`. The edit succeeded and lint passed, but Pyright reports that `_on_lens_compute` does not define an `apply_override` parameter, so the method signature must be updated to accept the new keyword argument. A warning notes the file was previously only partially read.

## Facts
- Replaced `command=self._on_lens_compute` with `command=lambda: self._on_lens_compute(apply_override=True)` on the "Compute optimum" Button
- File: /Users/davec/Camera Grid/scripts/perforated_mask_app.py
- Patch applied successfully; lint status ok
- Pyright ERROR [384:58]: No parameter named "apply_override" [reportCallIssue] — `_on_lens_compute` lacks the keyword argument
- Warning: file was previously read with pagination (partial view); re-read whole file before overwriting

## Concepts
- Tkinter Button command lambda binding
- Pyright reportCallIssue
- method signature mismatch

## Files
- `/Users/davec/Camera Grid/scripts/perforated_mask_app.py`

_Importance: 5 · Confidence: 1_
