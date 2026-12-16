---
type: CommandRun
title: List Himalaya Envelopes
description: Listing recent email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtqnm8al_3bc81b298a65
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-07T03:01:26.776167+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_220033
importance: 2
confidence: 1
---
# Summary

The user attempted to list the last 50 envelopes from the default account after 2026-09-06. The command executed successfully but returned no envelopes, accompanied by several IMAP protocol warnings from the imap_codec and imap_client modules.

## Facts
- Command used: himalaya envelope list --account default -s 50 after 2026-09-06 order by date desc
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ response
- IMAP client reported a missing required UNSEEN OK untagged response
- The envelope list returned an empty table structure

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
