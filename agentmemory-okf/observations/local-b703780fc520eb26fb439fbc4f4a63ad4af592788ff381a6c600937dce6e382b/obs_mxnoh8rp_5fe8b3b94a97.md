---
type: discovery
title: View PA Setup Reference Documentation
description: Reading references/where-answers-go.md for setup protocol
resource: agentmemory://observation/obs_mxnoh8rp_5fe8b3b94a97
tags: ["PA setup protocol", "memory management", "data persistence strategy", "user profile architecture", "human-in-the-loop review", "discovery"]
timestamp: 2026-12-14T19:41:04.549458+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 7
confidence: 1
---
# Summary

The agent retrieved the documentation defining where different types of user information and setup answers must be stored. This establishes the strict workflow for recording information, proposing changes, and the requirement for human review before updating permanent files like USER.md or SOUL.md.

## Facts
- No destination write happens before user review and explicit "apply" command.
- Setup `record` and `propose` save interview progress only; final files are updated via `/pa setup review`.
- Compact identity/role facts (name, timezone, etc.) are stored in USER.md via native memory.
- Persona, tone, and boundaries are stored in the Personal Assistant section of SOUL.md.
- Travel profiles and processes are stored in a PA user skill or a pinned operating manual.
- Real project rules are stored only in the context file currently loaded by Hermes.
- The `pa(operation="profile", ...)` command saves preferences to a ledger without writing files immediately.

## Concepts
- PA setup protocol
- memory management
- data persistence strategy
- user profile architecture
- human-in-the-loop review

## Files
- `references/where-answers-go.md`

_Importance: 7 · Confidence: 1_
