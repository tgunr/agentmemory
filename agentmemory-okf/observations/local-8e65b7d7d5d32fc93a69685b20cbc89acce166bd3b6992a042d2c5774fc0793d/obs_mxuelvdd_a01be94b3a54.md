---
type: task
title: PopClip Hermes extension E2E test report — all automated cases pass
description: Task t_cfb53eb2 (parent t_910c8483, root t_025d5325), extension com.davec.popclip.hermes
resource: agentmemory://observation/obs_mxuelvdd_a01be94b3a54
tags: ["end-to-end testing", "PopClip extension", "mock HTTP server", "idempotency key", "timeout handling", "task"]
timestamp: 2026-12-19T12:39:07.537470+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

End-to-end tests for the Hermes PopClip extension were run against the artifact from parent task t_910c8483. Every automated case passed on both Linux and macOS hosts using a mock Hermes server; the only remaining item is the interactive PopClip bar UI, which is blocked because it cannot be exercised over SSH.

## Facts
- Extension artifact Hermes.popclipext.zip (sha256 0798f02a…cfe3f8) produced by parent task t_910c8483
- All 8 required test cases PASS: selected text, clipboard fallback, empty clipboard, long text (100 KB), endpoint unavailable, bad token 401, timeout, successful send to mock endpoint
- Smoke suite 31/31 PASS without server; 37/37 PASS with mock server on both Linux pve and macOS pro.local; e2e-matrix.js 11/11 PASS on both hosts
- PopClip UI interaction matrix BLOCKED on macOS pro.local — cannot run interactively via SSH; everything else passed
- Environments: macOS 27.0 arm64, PopClip 2026.11 build 6285 (Setapp), Node v26.7.0, Python 3.9.6 on pro.local; Linux 7.0.14-26-pve x86_64, Node v24.13.0, Python 3.14.9 on pve
- New file tools/e2e-matrix.js written for this task, covering long text, real timeout, and server-side request counting

## Concepts
- end-to-end testing
- PopClip extension
- mock HTTP server
- idempotency key
- timeout handling

## Files
- `Hermes.popclipext.zip`
- `tools/e2e-matrix.js`
- `tools/smoke-test.js`
- `tools/validate-config.py`
- `tools/mock_hermes.py`

_Importance: 5 · Confidence: 1_
