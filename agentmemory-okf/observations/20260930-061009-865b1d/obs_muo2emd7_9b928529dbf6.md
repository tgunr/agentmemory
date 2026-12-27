---
type: CommandRun
title: Read task specs for gateway/project UI and bottom-rail tests
description: Terminal cat of two temporary task-body files
resource: agentmemory://observation/obs_muo2emd7_9b928529dbf6
tags: ["session state", "routing", "gateway APIs", "project switching", "UI data interface", "bottom rail", "automated tests", "loading and error states", "commandrun"]
timestamp: 2026-09-30T12:11:49.817047+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

A terminal command dumped two task specifications stored in temporary files. They define a reusable UI data interface for gateway, profile, and project context with project switching, plus automated bottom-rail coverage and edge-case handling. These details establish the required implementation and test behavior before code changes.

## Facts
- Command ran: cat /tmp/t_d7ec1037_body.txt; echo; echo ===; cat /tmp/t_107d4634_body.txt
- First spec requires inspecting application session state, routing, and gateway APIs to identify the canonical source for active gateway, profile, and project; adding or adapting a reusable data interface to expose these values to UI and support changing the active project for the current profile.
- First spec requires preserving existing behavior when any value is unavailable and handling loading and error states without crashing; acceptance criteria include UI reading all three context values, a valid project selection updating canonical session/project state, and safe rejection of invalid or unavailable projects.
- Second spec requires adding or updating automated tests for bottom-rail context and project switching: rendering gateway, profile, and project in the bottom rail; opening the project popup; loading profile-specific project choices; switching projects; and updating displayed context after a switch.
- Second spec requires tests for missing context, loading, empty project lists, failed project requests, and rejected selections; running the relevant existing test suite and fixing regressions; acceptance requires the main successful path covered end-to-end where the repository supports it, edge cases covered at appropriate unit or integration level, and all relevant checks passing.

## Concepts
- session state
- routing
- gateway APIs
- project switching
- UI data interface
- bottom rail
- automated tests
- loading and error states

## Files
- `/tmp/t_d7ec1037_body.txt`
- `/tmp/t_107d4634_body.txt`

_Importance: 5 · Confidence: 1_
