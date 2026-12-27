---
type: CommandRun
title: Inspect Hermes session request dumps structure
description: Terminal heredoc script parsed latest request_dump JSON to list tools, message roles, and model
resource: agentmemory://observation/obs_mxz2d3dd_3914ae4e1c76
tags: ["Hermes sessions", "request_dump JSON inspection", "API request body parsing", "tool definitions", "message roles", "heredoc python scripting", "commandrun"]
timestamp: 2026-12-22T18:55:13.489325+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

A diagnostic heredoc script inspected Hermes session request dumps to understand the API request payload shape. It revealed the tool inventory, message-role distribution, and model identifier for the latest session dump, useful for debugging or reconstructing agent behavior.

## Facts
- Found 37 dump files matching /home/davec/.hermes/sessions/request_dump_local-75c92a18*.json; sizes of last 5: 363548, 369010, 370873, 373094, 375244 bytes
- Latest dump's request body contains 36 tool definitions; first five names: browser_exec, clarify, delegate_task, execute_code, kanban_attach
- Message role counts: tool 60, assistant 36, user 2, system 1
- Model reported in request: subquadratic/subq-savant-1.5
- Command executed via heredoc and was auto-approved by a previously saved 'always' approval
- Exit code 0; no errors

## Concepts
- Hermes sessions
- request_dump JSON inspection
- API request body parsing
- tool definitions
- message roles
- heredoc python scripting

## Files
- `/home/davec/.hermes/sessions/request_dump_local-75c92a18*.json`

_Importance: 3 · Confidence: 1_
