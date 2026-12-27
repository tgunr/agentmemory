---
type: CommandRun
title: Himalaya message read fails due to unsupported --no-headers flag
description: Terminal loop attempted to read 5 emails across default and gmail accounts
resource: agentmemory://observation/obs_my3g3drn_0e4a3fd73b34
tags: ["himalaya CLI", "email retrieval", "shell scripting", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-25T20:30:39.731417+00:00
source: agentmemory
session_id: local-d44085bd5163686a4c2c125ba5266f476a870035ed79fecbb6c04083ef6660dc
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to read emails using the himalaya CLI across two accounts (default and gmail) but failed for all 5 message IDs because the --no-headers flag is not supported by himalaya message read. The shell loop continued through all iterations despite the errors, and the overall command exited with code 0. This indicates a CLI flag incompatibility that needs to be corrected in the email retrieval script.

## Facts
- Command iterated over 5 email specs: default:370255, default:370208, default:370254, gmail:115053, gmail:115044
- All 5 himalaya message read calls failed with "error: unexpected argument '--no-headers' found"
- Himalaya CLI suggested using '-- --no-headers' to pass it as a value, indicating the flag is not natively supported
- Shell script exited with code 0 despite all himalaya subcommand failures
- Duration: 246ms, task ID: cron:4146a8cc1cca:f381fa9b7c9149b5babac8c1b4dd44fa

## Concepts
- himalaya CLI
- email retrieval
- shell scripting
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
