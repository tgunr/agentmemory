---
type: CommandRun
title: Himalaya message read failed due to invalid --pre flag
description: Attempted to read emails from default and gmail accounts
resource: agentmemory://observation/obs_my0uuhm6_ceec58bc4653
tags: ["himalaya CLI", "email reading", "commandrun"]
timestamp: 2026-12-24T01:00:20.526468+00:00
source: agentmemory
session_id: local-82fec1d5e4c0547378b7e52384175d7f38a3b9c2aea8382c4c461a716c4e6953
importance: 3
confidence: 1
---
# Summary

The command tried to read three email messages using the himalaya CLI with a non-existent --pre flag, causing every invocation to fail with a usage error. The --pre flag must be removed; the correct syntax is himalaya message read --account <NAME> <ID>.

## Facts
- Command used: himalaya message read --account default --pre <ID> and --account gmail --pre 114954
- IDs attempted: 114954, 370073, 370082 (default), 114954 (gmail)
- Error: "unexpected argument '--pre' found"; correct usage is himalaya message read --account <NAME> <ID>
- Exit code 0 (outer shell), but all himalaya invocations failed

## Concepts
- himalaya CLI
- email reading

_Importance: 3 · Confidence: 1_
