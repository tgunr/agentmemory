---
type: file_write
title: Create HTML to Markdown stripping script
description: Writing /tmp/strip.py to process HTML knowledge base
resource: agentmemory://observation/obs_mupo9hlm_b54b255fe45d
tags: ["HTML to Markdown conversion", "regex content extraction", "data cleaning", "file_write"]
timestamp: 2026-10-01T15:11:28.087621+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A Python utility was created to clean and convert raw HTML content into a structured Markdown format. This is intended to prepare a knowledge base (kb.html) for easier processing by removing noise like scripts, styles, and layout boilerplate.

## Facts
- The script reads from /tmp/kb.html
- It uses regex to strip <script> and <style> tags
- It attempts to identify the main content container using <article> or <main> tags
- It converts HTML elements (h1-h6, br, li, table) into Markdown-like syntax
- The output is written to /tmp/kb.md

## Concepts
- HTML to Markdown conversion
- regex content extraction
- data cleaning

## Files
- `/tmp/strip.py`

_Importance: 4 · Confidence: 1_
