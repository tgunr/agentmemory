---
type: Error
title: execute_code execution blocked
description: Security policy prevents unattended arbitrary code execution
resource: agentmemory://observation/obs_mxomsoel_2116118dd3e4
tags: ["security policy", "unattended session", "arbitrary code execution", "subprocess security", "error"]
timestamp: 2026-12-15T11:41:44.973949+00:00
source: agentmemory
session_id: local-cc0f5ea17242bae046308b8f1ebf846babf1841ee67f8fb33de00f140da6503a
importance: 7
confidence: 1
---
# Summary

An attempt to run a Python script for workspace setup and remote file fetching via scp was blocked by the security engine. The system prevents arbitrary local Python execution (including subprocess calls) during unattended sessions to prevent unapproved side effects.

## Facts
- The tool call attempted to use shutil and subprocess (scp) to manage files in a workspace.
- Execution was blocked because the run was initiated by a Hermes turn without user presence for single-query approval.
- The code attempted to copy files from /tmp/cc-admin-work and scp files from root@10.1.2.1.

## Concepts
- security policy
- unattended session
- arbitrary code execution
- subprocess security

## Files
- `/tmp/cc-admin-work`
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3`

_Importance: 7 · Confidence: 1_
