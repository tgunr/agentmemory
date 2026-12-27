---
type: file_edit
title: Updated monkeypatch target to string path in test
description: pytest monkeypatch.setattr call changed in test_quick_command_args.py
resource: agentmemory://observation/obs_mu6xoehy_54e20efce103
tags: ["pytest monkeypatch", "subprocess mocking", "string-based monkeypatch target", "file_edit"]
timestamp: 2026-09-18T12:27:23.101251+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 4
confidence: 1
---
# Summary

A patch updated a pytest monkeypatch.setattr call in the quick command args test to use a string-based target path "subprocess.run" instead of the mt.subprocess module attribute reference. This aligns with pytest's recommended string-based monkeypatching pattern for clearer mock targets. Linting passed with no errors after the edit.

## Facts
- Changed monkeypatch.setattr from mt.subprocess module reference to "subprocess.run" string path
- File modified: /Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py
- Change occurred at line 115
- Patch applied successfully, lint status: ok

## Concepts
- pytest monkeypatch
- subprocess mocking
- string-based monkeypatch target

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py`

_Importance: 4 · Confidence: 1_
