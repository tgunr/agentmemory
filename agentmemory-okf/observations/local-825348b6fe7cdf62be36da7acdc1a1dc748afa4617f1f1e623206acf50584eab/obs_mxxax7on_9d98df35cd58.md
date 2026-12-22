---
type: CommandRun
title: Locate Printer class definition via grep in src/freefall
description: Searched src/freefall for class Printer with 30 lines of context
resource: agentmemory://observation/obs_mxxax7on_9d98df35cd58
tags: ["Printer class", "FrameSource Protocol", "CommandSink Protocol", "Python code search", "commandrun"]
timestamp: 2026-12-21T13:19:16.775373+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal grep search located the Printer class in src/freefall/brain/loop.py at line 340. The Printer class handles timestamped logging output using a SessionClock and also provides raw output. The same file contains Protocol definitions for FrameSource and CommandSink, relevant to the freefall brain loop architecture.

## Facts
- Command: grep -rn "class Printer" -A 30 src/freefall --include=*.py | head -50
- Printer class found at src/freefall/brain/loop.py:340
- Printer.__init__(self, clock: SessionClock, out: TextIO | None = None) stores clock and output stream
- Printer.__call__(self, msg: str) writes timestamped messages as [{clock.now():7.3f}] {msg}
- Printer.raw(self, msg: str) writes raw messages without timestamps
- Same file defines FrameSource Protocol (line 358) and CommandSink Protocol (line 366)
- Command succeeded with exit code 0, duration 234ms

## Concepts
- Printer class
- FrameSource Protocol
- CommandSink Protocol
- Python code search

## Files
- `src/freefall/brain/loop.py`

_Importance: 5 · Confidence: 1_
