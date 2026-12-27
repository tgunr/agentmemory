---
type: CommandRun
title: Himalaya message read failed due invalid --preview flag
description: Attempted to preview four email IDs with the himalaya CLI
resource: agentmemory://observation/obs_my1gap9v_719393c99b5c
tags: ["Himalaya CLI", "CLI argument syntax", "email message retrieval", "commandrun"]
timestamp: 2026-12-24T11:00:48.883355+00:00
source: agentmemory
session_id: local-80176429860e699316c023fd529bacb7efc8209b74b8a8fe63dc572b14a6a42f
importance: 1
confidence: 1
---
# Summary

A terminal command tried to read four emails using himalaya's message read with --preview. The flag is unsupported, so every attempt failed with an argument error and no message previews were returned. The command syntax likely needs adjustment or the preview flag should be omitted.

## Facts
- Command used /opt/homebrew/bin/himalaya to read messages for IDs 370020, 370022, 370044, and 370099.
- The command passed --preview after --account default, but himalaya reported: unexpected argument '--preview' found.
- The reported usage is himalaya message read --account <NAME> <ID>.
- All four attempts returned the same argument error; exit code was 0 and no message previews were produced.

## Concepts
- Himalaya CLI
- CLI argument syntax
- email message retrieval

_Importance: 1 · Confidence: 1_
