---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list envelopes via CLI
resource: agentmemory://observation/obs_mtwzwrba_249b7cedce14
tags: ["CLI argument parsing error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T13:32:10.433008+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_083053
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes with the Himalaya CLI failed because the arguments were parsed incorrectly. It appears 'date' was incorrectly associated with the '--page-size' flag due to a syntax error in the command construction.

## Facts
- Command used: himalaya envelope list -o json --account default -s date --page-size 20
- Error: invalid value 'date' for '--page-size <NUMBER>': invalid digit found in string
- Exit code was 0 despite the error output being captured in stderr/stdout

## Concepts
- CLI argument parsing error
- himalaya CLI

_Importance: 3 · Confidence: 1_
