---
type: CommandRun
title: API key comparison reveals truncated key in worker processes
description: Python script compared hashed OPENAI/KILO API keys from dotenv files and running worker process environments
resource: agentmemory://observation/obs_mxugxakw_34db3dc4479a
tags: ["API key injection", "process environment inspection", "/proc/PID/environ", "dotenv configuration mismatch", "commandrun"]
timestamp: 2026-12-19T13:43:59.696639+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 6
confidence: 1
---
# Summary

A diagnostic Python script compared SHA256 hashes of API keys stored in dotenv files against the OPENAI_API_KEY present in running worker process environments. The dotenv keys (311 chars) match each other but differ from the worker process keys (51 chars, hash e23fe0dfd047), indicating the workers are using a truncated or different key value than what is stored in the environment files.

## Facts
- Command ran via terminal tool with python3 heredoc, duration 921ms, exit code 0
- KILO_API_KEY and OPENAI_API_KEY from /home/davec/.hermes/.env and /home/davec/.agentmemory/.env both hash to 4db164aea1cf with length 311
- Worker processes PIDs 4047898 and 4047899 (dist/index.mjs) expose OPENAI_API_KEY with hash e23fe0dfd047 and length 51
- Key length mismatch: dotenv files have 311-character keys; worker processes have 51-character keys
- Command was auto-approved via saved 'always' approval after being flagged for script execution via heredoc

## Concepts
- API key injection
- process environment inspection
- /proc/PID/environ
- dotenv configuration mismatch

## Files
- `/home/davec/.hermes/.env`
- `/home/davec/.agentmemory/.env`
- `dist/index.mjs`

_Importance: 6 · Confidence: 1_
