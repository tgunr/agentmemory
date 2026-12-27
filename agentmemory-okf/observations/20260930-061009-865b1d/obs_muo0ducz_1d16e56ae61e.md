---
type: CommandRun
title: Static files list succeeded, git status failed with resource deadlock
description: Terminal command in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muo0ducz_1d16e56ae61e
tags: ["git", "static assets", "mmap resource deadlock", "commandrun"]
timestamp: 2026-09-30T11:15:14.288424+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

A terminal command enumerated the project's static assets successfully but could not inspect the git repository. Git status and log operations failed due to "Resource deadlock avoided" mmap errors while indexing .gitignore and .gitmodules, blocking repository state checks.

## Facts
- Static directory contains: basecoat.js, favicon-16x16.png, favicon-32x32.png, favicon.ico, fonts, imgtagplus-logo-512.png, imgtagplus-logo.svg, index.html, input.css, main.js, style.css, theme.js
- Git status and git log commands failed with "error: read error while indexing .gitignore/.gitmodules: Resource deadlock avoided" and "fatal: mmap failed: Resource deadlock avoided"
- Command exit code was 128, indicating a fatal git error
- Project root is /Users/davec/Desktop/DXF/imgtagplus

## Concepts
- git
- static assets
- mmap resource deadlock

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static`

_Importance: 3 · Confidence: 1_
