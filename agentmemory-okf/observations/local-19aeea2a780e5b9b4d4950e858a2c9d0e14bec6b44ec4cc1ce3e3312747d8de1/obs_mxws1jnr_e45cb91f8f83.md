---
type: CommandRun
title: jq command fails on h_a.json and h_g.json due to array structure mismatch
description: Terminal command run in /tmp, task cron:4146a8cc1cca:218a9ed98260403092a46d69fd7c271e
resource: agentmemory://observation/obs_mxws1jnr_e45cb91f8f83
tags: ["jq JSON parsing", "shell scripting", "array indexing error", "commandrun"]
timestamp: 2026-12-21T04:30:46.215378+00:00
source: agentmemory
session_id: local-19aeea2a780e5b9b4d4950e858a2c9d0e14bec6b44ec4cc1ce3e3312747d8de1
importance: 4
confidence: 1
---
# Summary

A shell loop used jq to parse h_a.json and h_g.json in /tmp, expecting arrays of objects with fields like .id and .subject. Both files errored because the array elements are themselves arrays, not objects, so jq cannot index them with string keys. The command was meant to extract message metadata and exclude Hermes Agent reply subjects.

## Facts
- Tool: terminal, command ran jq against /tmp/h_a.json and /tmp/h_g.json
- Error: jq cannot index array with string ("id") for both files, exit code 1
- Root cause: top-level JSON is an array, but elements are arrays not objects, so .id access fails
- Command intent: extract id, flags, date, from addr/name, subject (first 70 chars) as TSV, filter out "Re: Hermes Agent"
- Tool call ID: call_c486583cc7e58b75cb0be203

## Concepts
- jq JSON parsing
- shell scripting
- array indexing error

## Files
- `/tmp/h_a.json`
- `/tmp/h_g.json`

_Importance: 4 · Confidence: 1_
