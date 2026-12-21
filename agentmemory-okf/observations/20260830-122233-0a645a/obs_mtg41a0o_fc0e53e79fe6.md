---
type: CommandRun
title: PyPI package index speed test via SSH on pve.local
description: Ran curl diagnostics against PyPI hosts to check package download availability
resource: agentmemory://observation/obs_mtg41a0o_fc0e53e79fe6
tags: ["PyPI package index", "HTTP status codes", "SSH remote command execution", "package download speed test", "commandrun"]
timestamp: 2026-08-30T17:55:34.772369+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A diagnostic SSH command was run on pve.local to measure PyPI package index speed and package availability. The llama-cpp-python 0.3.9 source tarball returned HTTP 404 (not found), while the PyPI simple index page for the same package returned HTTP/2 200, indicating the index is reachable but that specific file URL is unavailable.

## Facts
- SSH target host: pve.local
- Tested download of https://files.pythonhosted.org/packages/source/l/llama-cpp-python/llama-cpp-python-0.3.9.tar.gz (first 20MB)
- Package tarball request returned HTTP 404, 0 bytes downloaded
- PyPI simple index https://pypi.org/simple/llama-cpp-python/ returned HTTP/2 200
- Both curl commands completed with exit code 0 and no errors

## Concepts
- PyPI package index
- HTTP status codes
- SSH remote command execution
- package download speed test

## Files
- `pve.local`

_Importance: 4 · Confidence: 1_
