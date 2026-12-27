---
type: CommandRun
title: Grep for --self-test in main.swift
description: Searched Freefall app source for self-test CLI argument references
resource: agentmemory://observation/obs_mxxi5vye_b6d01bd1c0e4
tags: ["CLI argument parsing", "Swift command-line app", "--self-test flag", "commandrun"]
timestamp: 2026-12-21T16:41:58.790861+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

The agent searched Freefall's main.swift for references to the --self-test CLI flag. Two matches were found: a usage comment at line 15 and argument-parsing code at line 540. The command completed successfully with no errors, documenting how the self-test feature is invoked and parsed.

## Facts
- Command: cd /Users/davec/Work/freefall && grep -n "self-test\|selfTest" app/Sources/FreefallApp/main.swift | head -10
- Exit code 0, status ok, duration 204ms
- Line 15: comment "//   Freefall --self-test DIR          onboarding to the Demo model and a dry run with the"
- Line 540: } else if let i = argv.firstIndex(of: "--self-test"), i + 1 < argv.count {

## Concepts
- CLI argument parsing
- Swift command-line app
- --self-test flag

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/main.swift`

_Importance: 3 · Confidence: 1_
