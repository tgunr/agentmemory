---
type: CommandRun
title: Himalaya envelope search failed due to misplaced option
description: CLI parsed --page-size as part of query filter
resource: agentmemory://observation/obs_mxvqiqk7_23acb3fdf9fb
tags: ["himalaya CLI", "email search syntax", "commandrun"]
timestamp: 2026-12-20T11:00:22.902155+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 2
confidence: 1
---
# Summary

The command attempted to search Gmail envelopes after 2026-12-18 with a page size of 60, but Himalaya treated `--page-size 60` as query text. The search did not execute and returned a syntax error. The option likely needs to be placed before the query or otherwise formatted according to Himalaya's CLI syntax.

## Facts
- Command run: cd ~; /opt/homebrew/bin/himalaya envelope search --account gmail after 2026-12-18 --page-size 60
- Himalaya returned parse error at `--page-size 60`: expected space between filters, `and`, `or`, or end of input
- The option was interpreted as part of the search query instead of a CLI flag

## Concepts
- himalaya CLI
- email search syntax

_Importance: 2 · Confidence: 1_
