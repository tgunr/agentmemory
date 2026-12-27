---
type: CommandRun
title: Check OKF indexing processes and indexed state
description: Verify whether okf_to_agentmemory / nightly_okf_index are running and inspect indexed.json
resource: agentmemory://observation/obs_mxu8akm2_157c68e6441b
tags: ["OKF indexing", "process monitoring", "commandrun"]
timestamp: 2026-12-19T09:42:22.682604+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 0.9
---
# Summary

A status check found no active OKF indexing processes and only one file recorded as indexed in indexed.json. This suggests the nightly indexing is not currently running and indexing progress is minimal.

## Facts
- No running processes matched 'okf_to_agentmemory' or 'nightly_okf_index'
- /home/davec/data/okf/indexed.json contains 1 entry: hermes__00b4fd68f194.md

## Concepts
- OKF indexing
- process monitoring

## Files
- `/home/davec/data/okf/indexed.json`

_Importance: 4 · Confidence: 0.9_
