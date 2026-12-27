---
type: CommandRun
title: yt_dlp import failed with ModuleNotFoundError
description: Diagnostic command to inspect yt_dlp version and --download-archive option
resource: agentmemory://observation/obs_mxz1llrp_781fd2b70929
tags: ["yt_dlp", "Python module import", "download_archive option", "pipeline exit code pitfall", "commandrun"]
timestamp: 2026-12-22T18:33:50.965848+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

An attempt to verify yt_dlp installation and inspect the --download-archive option failed because the yt_dlp Python module is not installed in the current environment. A follow-up grep targeted the yt_dlp downloader __init__.py under a uv-managed tool path, but the reported exit code is misleading due to piping. The diagnostic needs to be re-run without pipes to get accurate results.

## Facts
- Command ran python3 heredoc importing yt_dlp and calling options.parseOpts(["--download-archive"])
- Failed with ModuleNotFoundError: No module named 'yt_dlp'
- Second command grepped for "download_archive" in /home/davec/.local/share/uv/tools/yt-dlp/lib/python3.12/site-packages/yt_dlp/downloader/__init__.py
- Reported exit_code 0 is from the pipeline tail/head, not the Python script; run treated as FAILED
- Command was auto-approved via a saved 'always' approval for script execution via heredoc

## Concepts
- yt_dlp
- Python module import
- download_archive option
- pipeline exit code pitfall

## Files
- `/home/davec/.local/share/uv/tools/yt-dlp/lib/python3.12/site-packages/yt_dlp/downloader/__init__.py`

_Importance: 5 · Confidence: 1_
