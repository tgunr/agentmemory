---
type: CommandRun
title: Gmail envelope list via himalaya CLI
description: Listed 8 recent emails from Gmail account
resource: agentmemory://observation/obs_my0rmk7r_85ce4f47a3d8
tags: ["himalaya CLI", "email envelope list", "Gmail", "commandrun"]
timestamp: 2026-12-23T23:30:11.799091+00:00
source: agentmemory
session_id: local-7cdef45f4dc315c94a138c7d7182b2f117c7177c294d3fa2d77ec12c2afd78a8
importance: 3
confidence: 1
---
# Summary

The terminal executed himalaya to list Gmail email envelopes, successfully returning 8 messages with IDs, subjects, senders, dates, and sizes. The command completed with exit code 0 in 715ms. This is a routine email listing operation with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 8
- Tool: terminal, status: ok, exit_code: 0, duration_ms: 715
- Task ID: cron:4146a8cc1cca:a5c8272dd1c64a8e9565a3a31832b235
- Returned 8 emails including subjects: Show Me Your Notebooks, Re: Hermes Agent, Holiday printing starts with Winter Sale savings, 4 standout 2027 builds + a new pet tool
- Senders include Kilo, Quora Digest, davec@mac.com, MyMiniFactory, Atomm

## Concepts
- himalaya CLI
- email envelope list
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
