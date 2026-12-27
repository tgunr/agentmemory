---
type: CommandRun
title: Checked curator ledger for pinned skills
description: post_tool_call hook via terminal
resource: agentmemory://observation/obs_mt2zrp7l_68a999fde268
tags: ["skill pinning", "curator ledger", "Hermes skills", "commandrun"]
timestamp: 2026-08-21T13:35:09.151179+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 2
confidence: 1
---
# Summary

The agent executed a Python one-liner through the terminal to query the Hermes curator ledger for any pinned skills. The output confirms no skills are currently pinned, indicating the ledger is absent or empty of pin records. This is a routine state-check with no changes made.

## Facts
- Command inspected /Users/davec/.hermes/skills/.curator_ledger.jsonl for records with action == 'pin'
- Result: "No pinned skills" — either the ledger file does not exist or contains no pin actions
- Exit code was 0 with no error

## Concepts
- skill pinning
- curator ledger
- Hermes skills

## Files
- `/Users/davec/.hermes/skills/.curator_ledger.jsonl`

_Importance: 2 · Confidence: 1_
