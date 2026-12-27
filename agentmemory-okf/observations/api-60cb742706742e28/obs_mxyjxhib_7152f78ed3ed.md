---
type: FileRead
title: Read PopClip-Hermes end-to-end test report
description: TESTING.md for task t_cfb53eb2, extension com.davec.popclip.hermes
resource: agentmemory://observation/obs_mxyjxhib_7152f78ed3ed
tags: ["end-to-end testing", "PopClip extension", "mock Hermes server", "kanban task t_cfb53eb2", "fileread"]
timestamp: 2026-12-22T10:19:12.227498+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 5
confidence: 1
---
# Summary

Read the end-to-end test report for the Hermes PopClip extension. Every automated test case passed on both Linux and macOS hosts; the only remaining item is the interactive PopClip bar UI, which cannot be tested on the Linux worker and is blocked pending macOS access.

## Facts
- File read: /home/davec/.hermes/kanban/attachments/t_cfb53eb2/TESTING.md
- Task t_cfb53eb2, parent t_910c8483, root t_025d5325, dated 2026-12-19
- Extension artifact Hermes.popclipext.zip sha256 0798f02a…cfe3f8 produced by t_910c8483
- Environments: macOS pro.local (macOS 27.0 arm64, PopClip 2026.11 build 6285, Node v26.7.0, Python 3.9.6) and Linux pve (Linux 7.0.14-26-pve x86_64, Node v24.13.0, Python 3.14.9)
- All automated suites passed on both hosts: validate-config.py, smoke-test.js (31/31 stubbed, 37/37 live), e2e-matrix.js (11/11 live)
- PopClip UI interaction matrix is BLOCKED on Linux because PopClip is macOS-only
- Tested cases include selected text, clipboard fallback, empty clipboard, long text (100 KB), endpoint unavailable, and bad token

## Concepts
- end-to-end testing
- PopClip extension
- mock Hermes server
- kanban task t_cfb53eb2

## Files
- `/home/davec/.hermes/kanban/attachments/t_cfb53eb2/TESTING.md`

_Importance: 5 · Confidence: 1_
