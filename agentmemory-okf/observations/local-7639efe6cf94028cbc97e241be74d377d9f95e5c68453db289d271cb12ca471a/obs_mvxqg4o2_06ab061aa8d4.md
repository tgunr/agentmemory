---
type: CommandRun
title: Listed Hermes home project with one folder
description: Checked Hermes project list for a 'home' entry
resource: agentmemory://observation/obs_mvxqg4o2_06ab061aa8d4
tags: ["Hermes CLI", "project list", "Home Directory", "commandrun"]
timestamp: 2026-11-01T11:14:28.895126+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 2
confidence: 1
---
# Summary

The command inspected Hermes projects and found a project named home classified as Home Directory with one folder. This suggests the home project is present and has a single associated folder.

## Facts
- Command: cd ~/.hermes/hermes-agent && ./.hermes/bin/hermes project list 2>&1 | grep -i "home"
- Output showed one entry: '* home                     Home Directory  [1 folder(s)]'.
- Command exited with code 0 and no error output.

## Concepts
- Hermes CLI
- project list
- Home Directory

_Importance: 2 · Confidence: 1_
