---
type: CommandRun
title: PopClip test harness documentation extracted via grep
description: Searched /tmp/pc-js.md for "test harness" context
resource: agentmemory://observation/obs_mxuehdmh_f84b5db062d0
tags: ["PopClip test harness", "JavaScriptCore", "command-line execution", "commandrun"]
timestamp: 2026-12-19T12:35:37.913277+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

A terminal grep command located the Test Harness section in PopClip's JavaScript documentation at /tmp/pc-js.md. The output describes how to run JavaScript files in PopClip's environment via command line, including execution syntax, exit codes, print() usage, and popclip object limitations. This matters for understanding how to test PopClip extensions outside the GUI.

## Facts
- Command: grep -n -i -B3 -A15 "test harness" /tmp/pc-js.md | head -60
- Exit code 0, no error; duration 125ms
- Test Harness section starts at line 353 of /tmp/pc-js.md
- Activation: /Applications/PopClip.app/Contents/MacOS/PopClip run myfile.js myfunc
- Exit status: 0 on success, 1 on error/exception
- Test harness scripts use global print(), not console.log()
- popclip object properties return blank data in test harness
- JavaScript engine is JavaScriptCore; ES2023 features available on macOS 13+

## Concepts
- PopClip test harness
- JavaScriptCore
- command-line execution

## Files
- `/tmp/pc-js.md`

_Importance: 5 · Confidence: 1_
