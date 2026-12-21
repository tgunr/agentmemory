---
type: CommandRun
title: Himalaya message list subcommand rejected
description: Attempted to list and view message id 112049 on the default account
resource: agentmemory://observation/obs_mto6ntlc_1355e8259c26
tags: ["Himalaya CLI", "CLI subcommand syntax", "message inspection", "commandrun"]
timestamp: 2026-09-05T09:31:15.211976+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_043029
importance: 2
confidence: 1
---
# Summary

A terminal command tried to list and then view a specific message through the himalaya CLI. The list subcommand was not recognized, so the expected message inspection failed despite the tool reporting exit_code 0. This suggests the CLI syntax or installed himalaya version may differ from the assumed command.

## Facts
- Ran himalaya message list --account default id 112049 followed by himalaya message view --account default id 112049.
- Himalaya returned: error: unrecognized subcommand 'list'.
- Usage showed himalaya message [OPTIONS] <COMMAND>, indicating the message command expects a different subcommand structure.
- The observation output contained no message content from message view.

## Concepts
- Himalaya CLI
- CLI subcommand syntax
- message inspection

_Importance: 2 · Confidence: 1_
