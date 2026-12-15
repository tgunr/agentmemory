---
type: CommandRun
title: List Himalaya envelopes
description: Executing himalaya cli command to list envelopes
resource: agentmemory://observation/obs_mxof5s0m_a39833da89ec
tags: ["Himalaya CLI", "envelope management", "CLI automation", "commandrun"]
timestamp: 2026-12-15T08:07:59.254259+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 3
confidence: 1
---
# Summary

The agent attempted to list available envelopes using the Himalaya CLI tool. The command executed successfully with no errors, indicating the default account is accessible and the envelope service is responding.

## Facts
- Command used: himalaya envelope list --account default --page-size 10 --json
- Execution returned exit code 0
- Command was wrapped in a timeout and head truncation for safe output handling

## Concepts
- Himalaya CLI
- envelope management
- CLI automation

_Importance: 3 · Confidence: 1_
