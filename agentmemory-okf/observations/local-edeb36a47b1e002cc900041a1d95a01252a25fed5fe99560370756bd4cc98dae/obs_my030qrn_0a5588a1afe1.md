---
type: CommandRun
title: himalaya envelope list help via SSH
description: Terminal command on mini.local queried himalaya CLI help successfully
resource: agentmemory://observation/obs_my030qrn_0a5588a1afe1
tags: ["himalaya CLI", "envelope listing", "mail backend configuration", "CLI help output", "commandrun"]
timestamp: 2026-12-23T12:01:23.075312+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 2
confidence: 1
---
# Summary

A terminal command ran over SSH to mini.local and requested himalaya envelope list --help; it succeeded in 693 ms with no error. The help output documents options for listing mail envelopes by mailbox, page, account, backend, output format, and logging. This supports understanding envelope query behavior without changing mail state.

## Facts
- Command executed with timeout 60 over SSH in BatchMode=yes against mini.local and ran himalaya envelope list --help; status was ok with no error and duration 693 ms.
- himalaya envelope list orders envelopes by date descending, newest first, and uses envelope search for filtering or sorting via the shared search query DSL.
- Options include -m/--mailbox for mailbox alias or backend-native id, -p/--page starting at 1, -s/--page-size using merged envelope.list.page-size or fallback 25, and -w/--max-width for table width.
- Other options include -r/--recipient for To instead of From, --has-attachment for an ATT column at possible extra lookup cost, -c/--config for multiple colon-separated config paths and HIMALAYA_CONFIG, and -a/--account.
- --backend accepts auto or imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, or smtp with default auto; --json enables JSON output; --log-level accepts off, error, warn, info, debug, or trace and overrides RUST_LOG when present.
- The captured help output was truncated after the --log-level trace description.

## Concepts
- himalaya CLI
- envelope listing
- mail backend configuration
- CLI help output

_Importance: 2 · Confidence: 1_
