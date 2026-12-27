---
type: CommandRun
title: grep for alsoShowCompatible in JS files failed due to repetition limit
description: terminal command in /tmp/atomm
resource: agentmemory://observation/obs_mxkvosqz_105498ff3aac
tags: ["grep regex repetition limit", "code search", "commandrun"]
timestamp: 2026-12-12T20:39:35.819457+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 2
confidence: 1
---
# Summary

A grep command attempted to extract 300 characters before and 200 after the string "alsoShowCompatible" in JS files under /tmp/atomm, but GNU grep rejected the pattern because the repetition count exceeds its maximum of 255. No results were returned. A follow-up should use a lower repetition bound or an alternative tool.

## Facts
- Command: grep -ohE '.{300}alsoShowCompatible.{200}' *.js | head -4
- grep error: maximum repetition exceeds 255
- Exit code 0 but no matching output produced
- Search target: alsoShowCompatible string in /tmp/atomm/*.js

## Concepts
- grep regex repetition limit
- code search

## Files
- `/tmp/atomm/*.js`

_Importance: 2 · Confidence: 1_
