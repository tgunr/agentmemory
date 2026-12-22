---
type: CommandRun
title: Search readback mentions in Freefall repo
description: Grep across markdown, Python, Swift, and JSON files in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxgir9l_fd517d94149a
tags: ["readback verification", "Accessibility API", "focus activation and app frontness", "cross-platform screen capture", "pytest regression tests", "Swift JSONDecoder", "commandrun"]
timestamp: 2026-12-21T15:56:00.009414+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

A repository-wide grep found many uses of readback across docs, tests, Swift client code, and focus logic. The results cluster around accessibility verification, capture pipeline implementation, and test assertions that confirm the intended app or UI state after actions.

## Facts
- Command searched case-insensitively for readback, read back, reads back, and read-back in *.md, *.py, *.swift, and *.json, excluding node_modules, returned up to 40 lines, and exited 0.
- Results document readback in capture paths: clients/MONOREPO.md:99 mentions D3D11 readback for Private mode per target window; clients/windows/README.md:51 mentions Windows.Graphics.Capture, D3D11 staging readback, and WIC JPEG with frame.rs cropping and fitting the longer edge to 1920.
- Swift client references include app/Sources/FreefallClient/AX.swift:170 stating an AXSecureTextField value is never read back or reported; app/Sources/FreefallClient/Executor.swift:15 describes AX read-back and other facts for computer.command.results.observed; app/Sources/FreefallClient/KeychainWrite.swift:13 says keychain values are never read back.
- Tests include tests/test_cli_refocus.py:561, 570, 592, and 669 covering read-back after activation and app focus ordering, plus tests/test_bench_live.py:112 for calibration requiring fixture readback even after zero exit and tests/test_app_notes.py:374 about Swift JSONDecoder reading back unicode escapes.
- README.md:330 describes an end-to-end background-mode test where Freefall types into FixtureApp, presses Search, and reads back the result label "Results for Jev" through Accessibility while the frontmost app stays the same.
- Implementation references include src/freefall/act/focus.py:11-12 opening by bundle id with /usr/bin/open -b and reading back the target, and focus.py:125 tracking whether the app was read back as pid; src/freefall/brain/loop.py:85 references bringing an app forward to read back as frontmost in _retarget.

## Concepts
- readback verification
- Accessibility API
- focus activation and app frontness
- cross-platform screen capture
- pytest regression tests
- Swift JSONDecoder

## Files
- `clients/MONOREPO.md`
- `clients/windows/README.md`
- `app/Tests/FreefallCoreTests/AppNotesTests.swift`
- `app/Sources/FreefallClient/AX.swift`
- `app/Sources/FreefallClient/Executor.swift`
- `app/Sources/FreefallClient/KeychainWrite.swift`
- `tests/test_cli_refocus.py`
- `tests/test_bench_live.py`
- `tests/test_app_notes.py`
- `README.md`
- `src/freefall/act/focus.py`
- `src/freefall/brain/loop.py`

_Importance: 2 · Confidence: 1_
