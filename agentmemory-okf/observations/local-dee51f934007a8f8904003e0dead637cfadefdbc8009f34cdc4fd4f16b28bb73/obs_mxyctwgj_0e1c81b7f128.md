---
type: CommandRun
title: Himalaya envelope list fails with unsupported -o flag
description: Terminal command executed in /private/tmp
resource: agentmemory://observation/obs_mxyctwgj_0e1c81b7f128
tags: ["himalaya CLI", "command-line argument validation", "exit code 2", "commandrun"]
timestamp: 2026-12-22T07:00:27.667578+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from two himalaya accounts using JSON output via the -o flag, but the himalaya CLI does not support that argument for the envelope list subcommand. Both calls failed with exit code 2, produced empty output files, and returned usage errors indicating -o is unexpected. The command needs to be revised to use a supported output format option or remove the flag.

## Facts
- Command ran himalaya envelope list for accounts "default" and "gmail" with --page-size 60 -o json
- Both invocations exited with code 2
- Error message: "unexpected argument '-o' found" for both accounts
- Output files def.json and gm.json are 0 bytes
- stderr files contain CLI usage info suggesting --help
- Command duration was 1517ms

## Concepts
- himalaya CLI
- command-line argument validation
- exit code 2

## Files
- `/tmp/def.json`
- `/tmp/gm.json`
- `/tmp/def.err`
- `/tmp/gm.err`

_Importance: 4 · Confidence: 1_
