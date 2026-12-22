---
type: CommandRun
title: Himalaya envelope list command help
description: Inspected himalaya envelope list CLI options and defaults
resource: agentmemory://observation/obs_mxvpg08v_a673f2ed8c6d
tags: ["Himalaya CLI", "envelope list", "mailbox alias resolution", "pagination", "comfy-table rendering", "email search query DSL", "commandrun"]
timestamp: 2026-12-20T10:30:15.869641+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 2
confidence: 1
---
# Summary

The terminal command inspected Himalaya's envelope list help and completed successfully. It documents mailbox alias resolution, pagination defaults, table width behavior, recipient and attachment toggles, and config override, which are useful for scripting or debugging mail listing.

## Facts
- The terminal command exited with code 0 and documented listing envelopes for the active account regardless of the underlying backend.
- Envelopes are ordered by date descending, most recent first; envelope search filters and/or sorts with the shared search query DSL.
- Usage is himalaya envelope list [OPTIONS].
- Mailbox option -m or --mailbox resolves a mailbox name against [mailbox.alias] case-insensitively; raw backend-native ids are accepted and returned verbatim when no alias matches; omitting it falls back to the id mapped to the inbox alias.
- Page option -p or --page starts at 1, with page 1 holding the most recent envelopes, and defaults to 1.
- Page-size option -s or --page-size limits envelopes per page; when omitted it uses merged envelope.list.page-size config, and if neither is set the hard fallback is 25.
- Max-width option -w or --max-width sets the maximum rendered table width in terminal columns, overrides comfy-table auto-detection, and columns shrink with ellipsis if needed.
- Recipient option -r or --recipient renders To recipients instead of From senders, useful for sent folders.
- Attachment option --has-attachment populates the ATT column but can cost an extra lookup per envelope depending on backend, so it is opt-in.
- Config option -c or --config overrides the default configuration file path; given paths are shell-expanded then canonicalized if applicable.

## Concepts
- Himalaya CLI
- envelope list
- mailbox alias resolution
- pagination
- comfy-table rendering
- email search query DSL

_Importance: 2 · Confidence: 1_
