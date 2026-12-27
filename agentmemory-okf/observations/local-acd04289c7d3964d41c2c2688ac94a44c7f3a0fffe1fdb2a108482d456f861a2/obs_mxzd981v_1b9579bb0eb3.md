---
type: CommandRun
title: himalaya envelope list failed with invalid page-size argument
description: Terminal command execution
resource: agentmemory://observation/obs_mxzd981v_1b9579bb0eb3
tags: ["himalaya CLI", "email client", "command-line argument validation", "commandrun"]
timestamp: 2026-12-23T00:00:08.707197+00:00
source: agentmemory
session_id: local-acd04289c7d3964d41c2c2688ac94a44c7f3a0fffe1fdb2a108482d456f861a2
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya version and attempted to list envelopes. Version output shows v2.1.0 with multiple backend features on macOS aarch64. The envelope list subcommand rejected page-size as an unexpected argument, indicating incorrect CLI syntax for listing envelopes.

## Facts
- himalaya v2.1.0 installed with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macOS aarch64
- Command attempted: himalaya envelope list --account default page-size 25
- Error: unexpected argument 'page-size' found
- himalaya envelope list does not accept page-size as a positional argument
- Exit code 0 because shell pipeline exit code reflected head, not himalaya

## Concepts
- himalaya CLI
- email client
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
