---
type: FileRead
title: Read CHANGELOG.md for ImgTagPlus project
description: Unreleased changelog entries including TUI updates, security hardening, and Python 3.10 minimum requirement
resource: agentmemory://observation/obs_muokjwo2_ca5afd0afbd4
tags: ["changelog", "TUI navigation", "security hardening", "Python version requirement", "Florence-2 model compatibility", "fileread"]
timestamp: 2026-09-30T20:39:49.535710+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 3
confidence: 1
---
# Summary

Read the first 40 lines of the CHANGELOG.md for the ImgTagPlus project, revealing unreleased changes including TUI navigation improvements, security hardening (CSRF, rate limiting, XSS protection), a breaking change to Python 3.10 minimum, and Florence-2 model compatibility gating. The output was truncated with 12 additional lines remaining.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md
- Format follows Keep a Changelog 1.1.0
- Unreleased Added: TUI arrow key navigation, auto-focus first button, "Server detected" toast, ExitConfirmScreen modal
- Unreleased Changed: q binding delegates to action_quit(), command palette disabled, /health endpoint, rate limiting, CSRF origin validation, SSE connection limit, XSS escapeHtml
- Breaking: Minimum Python version is now 3.10 (was 3.9)
- Florence-2 trust_remote_code guarded to pinned revision allowlist; compatibility patches version-gated to transformers 4.44-4.x
- Zero-images edge case handling with yellow UI state, WARNING log, and progress callback signal
- Total lines: 52, file size: 2993 bytes, output truncated at line 40

## Concepts
- changelog
- TUI navigation
- security hardening
- Python version requirement
- Florence-2 model compatibility

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md`

_Importance: 3 · Confidence: 1_
