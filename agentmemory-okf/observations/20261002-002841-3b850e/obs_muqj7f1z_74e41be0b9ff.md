---
type: CommandRun
title: Run probe_pollution.py script
description: Investigating tag pollution during rescan process
resource: agentmemory://observation/obs_muqj7f1z_74e41be0b9ff
tags: ["data pollution", "tagging system", "unvetted machine output", "metadata preservation", "commandrun"]
timestamp: 2026-10-02T05:37:39.572751+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 7
confidence: 1
---
# Summary

The probe script demonstrates a data pollution issue where rescanning a profile overwrites human-confirmed user tags with unvetted machine-derived tags. This includes loss of metadata like 'set_at_utc' and degradation of the 'confirmed_by' status. The system is failing to maintain the distinction between human input and machine output as required by the contract.

## Facts
- user_tags BEFORE rescan: {'process': {'confirmed_by': 'user', 'key': 'PROFILE_CUT', 'label': 'Profile Cut', 'set_at_utc': '2026-10-01T20:07:00Z'}}
- user_tags AFTER rescan: {'geometry_kind': {'confirmed_by': 'unvetted', 'key': 'TEXT_BLOCK', 'label': 'Text Block'}, 'process': {'confirmed_by': 'unvetted', 'key': 'PROFILE_CUT', 'label': 'Profile Cut'}}
- The 'process' tag's 'confirmed_by' field changed from 'user' to 'unvetted' after rescan
- The 'set_at_utc' field was lost during the rescan
- Geometry kind guesses are being stamped into user_tags as 'unvetted'

## Concepts
- data pollution
- tagging system
- unvetted machine output
- metadata preservation

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_pollution.py`

_Importance: 7 · Confidence: 1_
