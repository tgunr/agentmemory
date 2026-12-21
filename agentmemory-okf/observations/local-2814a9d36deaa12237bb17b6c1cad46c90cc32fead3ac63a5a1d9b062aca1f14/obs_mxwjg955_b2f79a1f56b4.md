---
type: CommandRun
title: himalaya CLI version check and envelope list argument error
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxwjg955_b2f79a1f56b4
tags: ["himalaya email CLI", "command-line argument parsing", "macOS homebrew", "commandrun"]
timestamp: 2026-12-21T00:30:15.881947+00:00
source: agentmemory
session_id: local-2814a9d36deaa12237bb17b6c1cad46c90cc32fead3ac63a5a1d9b062aca1f14
importance: 3
confidence: 1
---
# Summary

The agent checked the himalaya email CLI version (v2.1.0) and attempted to list envelopes for the default account on 2026-12-20. The envelope list subcommand does not accept a positional date argument, producing a usage error, though the overall shell command exited 0 because the pipeline's exit status came from head.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Build features include smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- `himalaya envelope list --account default date 2026-12-20` failed with error: unexpected argument 'date' found
- Shell command exit code was 0 despite the himalaya error, likely due to the head pipeline

## Concepts
- himalaya email CLI
- command-line argument parsing
- macOS homebrew

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
