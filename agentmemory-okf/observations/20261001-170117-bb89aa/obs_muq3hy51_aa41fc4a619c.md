---
type: CommandRun
title: GitHub repository metadata queried via REST API
description: Inline Python script flagged HIGH by security scan, auto-approved
resource: agentmemory://observation/obs_muq3hy51_aa41fc4a619c
tags: ["GitHub REST API", "repository metadata", "license detection", "security scan inline interpreter", "commandrun"]
timestamp: 2026-10-01T22:17:56.995452+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 3
confidence: 1
---
# Summary

A terminal command used Python and urllib to query the GitHub REST API for four repositories, printing license, star count, push date, and primary language. The inline script triggered a HIGH severity security scan flag for dynamic code execution but was auto-approved. Results show repositories with MIT, Apache-2.0, and no licenses across TypeScript, Swift, Dart, and JavaScript.

## Facts
- creatorsgarten/inventory: 6 stars, NONE license, pushed 2025-03-21, TypeScript
- marko-p/SpoolKid: 15 stars, MIT license, pushed 2026-10-01, Swift
- SontranBK/nfc_mobile_app: 15 stars, Apache-2.0 license, pushed 2023-01-10, Dart
- lukaszwatral/ShelfMate: 3 stars, MIT license, pushed 2026-01-04, JavaScript
- Command flagged HIGH for inline interpreter with suspicious payload and auto-approved by smart approval

## Concepts
- GitHub REST API
- repository metadata
- license detection
- security scan inline interpreter

_Importance: 3 · Confidence: 1_
