---
type: CommandRun
title: Himalaya envelope list command rejected 'Junk' argument
description: Terminal command listing Gmail Junk folder envelopes failed
resource: agentmemory://observation/obs_mxzkruo6_631465ff4920
tags: ["himalaya CLI", "command-line argument parsing", "email envelope listing", "commandrun"]
timestamp: 2026-12-23T03:30:35.142489+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from the Gmail Junk folder using the himalaya CLI, but failed because 'Junk' was supplied as a positional argument rather than a valid option. The command produced a usage error yet returned exit code 0. This indicates a syntax issue in how the folder name was passed to himalaya envelope list.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail Junk --page-size 10 2>&1 | head -30
- Error output: unexpected argument 'Junk' found
- Shell exit code: 0 despite error message
- Tool duration: 180ms, status: ok

## Concepts
- himalaya CLI
- command-line argument parsing
- email envelope listing

_Importance: 3 · Confidence: 1_
