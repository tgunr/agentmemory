---
type: CommandRun
title: Himalaya Gmail search error and Quora digest read
description: Terminal command searched for fduncanh mail and read Gmail message 114974
resource: agentmemory://observation/obs_my1u870o_4ee94ff0ee74
tags: ["himalaya CLI", "Gmail mail search syntax", "Quora email digest", "terminal pipeline exit code", "commandrun"]
timestamp: 2026-12-24T17:30:46.536337+00:00
source: agentmemory
session_id: local-e1af6a60cfbf2fac1d1973281a5713bf9dc0841dc78d98af53009dd28aeb7a91
importance: 2
confidence: 1
---
# Summary

The command attempted to use the Himalaya mail CLI to search Gmail for messages from fduncanh, but the filter syntax caused an error. It then successfully read Aquamacs-related Gmail message 114974, which contained a Quora newsletter digest.

## Facts
- The Himalaya envelope search for sender fduncanh failed with a filter syntax error: found '-' expected space between filters, `and`, `or`, or end of input.
- Reading Gmail message 114974 succeeded and returned a Quora digest dated Thu, 24 Dec 2026 05:08:20 +0000 from english-quora-digest@quora.com to davec@polymicro.net.
- The message subject begins with "Miss America, 1924 This photo was taken as Ruth Malcolmson was crowned Miss Philadelph..." and the body contains multiple Quora questions and answers for Dave.
- The overall terminal command reported exit_code 0 and status ok even though the envelope search portion produced an error.

## Concepts
- himalaya CLI
- Gmail mail search syntax
- Quora email digest
- terminal pipeline exit code

_Importance: 2 · Confidence: 1_
