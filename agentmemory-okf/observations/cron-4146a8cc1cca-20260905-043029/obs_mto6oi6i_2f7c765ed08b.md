---
type: CommandRun
title: Failed Himalaya message read
description: Attempted to read a specific message using the Himalaya CLI
resource: agentmemory://observation/obs_mto6oi6i_2f7c765ed08b
tags: ["CLI syntax error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-05T09:31:47.078336+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_043029
importance: 2
confidence: 1
---
# Summary

The attempt to read a message via the Himalaya CLI failed due to a syntax error. The tool is interpreting the literal string 'id' as part of the ID argument instead of a flag or keyword.

## Facts
- Command executed: himalaya message read --account default id 112050
- Error: invalid value 'id' for '<ID>...': invalid digit found in string
- The CLI rejected the 'id' keyword as part of the value argument

## Concepts
- CLI syntax error
- himalaya CLI

_Importance: 2 · Confidence: 1_
