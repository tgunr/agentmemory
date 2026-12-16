---
type: CommandRun
title: Search Himalaya envelopes
description: Executing cli search for urgent subjects
resource: agentmemory://observation/obs_mxox9uhb_2b49192101b1
tags: ["cli search", "himalaya envelope", "commandrun"]
timestamp: 2026-12-15T16:35:02.159861+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 2
confidence: 1
---
# Summary

The user attempted to search for Himalaya envelopes with the subject "urgent" using the command line interface. No matching envelopes were found in the default account.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --page-size 100 --json "subject urgent"
- The search returned zero results: {"envelopes":[]}
- Exit code was 0 (success)

## Concepts
- cli search
- himalaya envelope

_Importance: 2 · Confidence: 1_
