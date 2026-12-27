---
type: CommandRun
title: Swift test suite passed but terminal command exited with code 1
description: Ran tail on /tmp/ff-swift-test.log and checked process 78077
resource: agentmemory://observation/obs_mxw141u8_9d99be1257bc
tags: ["Swift XCTest", "terminal command execution", "exit code discrepancy", "proceso de prueba", "commandrun"]
timestamp: 2026-12-20T15:56:53.456656+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command tailed the Swift test log and checked for a running process. All 102 tests across 4 suites passed successfully, including SpeechModelsTests, but the command exited with code 1, likely because the ps command found no process matching PID 78077. The test results themselves were fully green.

## Facts
- Command: tail -5 /tmp/ff-swift-test.log; echo; ps -o pid,etime -p 78077 2>/dev/null
- 102 tests in 4 suites passed after 1.661 seconds
- Test aRejectedHashIsShownAndNothingIsSelected() passed after 0.085 seconds
- Test cancelStopsTheToolAndTheModelIsMissing() passed after 0.356 seconds
- Suite SpeechModelsTests passed after 1.661 seconds
- ps output showed only header "PID ELAPSED" with no matching process
- Exit code was 1 despite all tests passing; is_error: true
- Tool call ID: chatcmpl-tool-e2808b6f0bf346afaee242c9733be167

## Concepts
- Swift XCTest
- terminal command execution
- exit code discrepancy
- proceso de prueba

## Files
- `/tmp/ff-swift-test.log`

_Importance: 4 · Confidence: 1_
