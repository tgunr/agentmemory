---
type: FileRead
title: Read test_server_browse.py browse directory tests
description: post_tool_call hook for read_file on /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py
resource: agentmemory://observation/obs_mupvg53s_b6eb6cfbd6e6
tags: ["pytest async tests", "directory browsing", "monkeypatching", "fileread"]
timestamp: 2026-10-01T18:32:35.796696+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read the test file for imgtagplus server browse_directory functionality. The file contains two async pytest tests verifying directory listing behavior (excluding hidden dirs and files) and home directory defaulting when path is None. Both tests mock the rate limit checker.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py
- File contains 41 lines, 1142 bytes, not truncated
- Tests use pytest with @pytest.mark.asyncio for async tests
- test_browse_directory_lists_child_directories: verifies browse_directory lists child directories, excludes hidden directories (.hidden) and files (image.jpg)
- test_browse_directory_defaults_to_home: verifies browse_directory defaults to Path.home() when path is None
- Both tests monkeypatch server._check_rate_limit to return True
- browse_directory returns dict with keys: current_path, items, sandbox
- items entries have keys: name, path, is_dir
- sandbox is False when browsing defaults to home

## Concepts
- pytest async tests
- directory browsing
- monkeypatching

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`

_Importance: 3 · Confidence: 1_
