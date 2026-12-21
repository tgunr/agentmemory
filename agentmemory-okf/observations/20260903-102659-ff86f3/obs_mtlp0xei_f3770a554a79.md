---
type: file_write
title: Created /tmp/strip.py HTML sanitization script
description: post_tool_call hook writing a Python utility to strip HTML from stdin
resource: agentmemory://observation/obs_mtlp0xei_f3770a554a79
tags: ["HTML tag stripping", "Python regex", "text sanitization", "file_write"]
timestamp: 2026-09-03T15:42:01.235462+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 3
confidence: 1
---
# Summary

A small Python utility was written to /tmp/strip.py that reads HTML from stdin, removes script and style tags, strips remaining markup, unescapes entities, normalizes whitespace, and outputs up to 6000 characters of plain text. The write succeeded with lint passing and the file was verified.

## Facts
- Tool: write_file
- Path: /tmp/strip.py (resolved to /private/tmp/strip.py)
- Bytes written: 216
- Directories created: true; verified: true; lint status: ok
- Script removes <script> and <style> blocks, strips all HTML tags, unescapes HTML entities, collapses whitespace, and prints first 6000 characters

## Concepts
- HTML tag stripping
- Python regex
- text sanitization

## Files
- `/tmp/strip.py`

_Importance: 3 · Confidence: 1_
