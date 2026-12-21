---
type: FileRead
title: Read productivity-tools skill reference for Himalaya email CLI
description: Documentation on configuring and operating himalaya CLI from the terminal
resource: agentmemory://observation/obs_mt6mdyuz_9d8b812ee178
tags: ["Himalaya CLI", "IMAP/SMTP configuration", "folder aliases", "TOML configuration", "MML message composition", "terminal email client", "PTY interactive mode", "Gmail Sent Mail mapping", "fileread"]
timestamp: 2026-08-24T02:31:38.168517+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_213001
importance: 4
confidence: 1
---
# Summary

Loaded the productivity-tools skill reference for the Himalaya email CLI, covering installation, config.toml account setup, and Hermes integration guidance. The most operationally important detail is the v1.2.0 folder alias syntax: using the ignored singular `[accounts.NAME.folder.alias]` form on Gmail causes non-zero exits after successful SMTP delivery, and retries produce duplicate sent emails. Composing should be done via piped MML input rather than interactive editors for reliability.

## Facts
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, and Sendmail backends, distinct from the Hermes Email gateway adapter (which uses Hermes' built-in IMAP/SMTP adapter).
- Prerequisites: himalaya CLI installed, config at ~/.config/himalaya/config.toml, and IMAP/SMTP credentials stored securely.
- Install options: install.sh with PREFIX=~/.local, brew install himalaya, or cargo install himalaya --locked.
- Config setup via `himalaya account configure` wizard (requires PTY/interactive) or manual TOML with [accounts.NAME] sections defining backend.type/host/port/encryption/login and backend.auth.cmd (e.g. `pass show email/imap`).
- Sender-side config uses message.send.backend.* keys with SMTP type, port 587, start-tls.
- Critical gotcha: folder aliases must use plural dotted keys `folder.aliases.inbox/sent/drafts/trash` directly under [accounts.NAME] (himalaya v1.2.0+). The pre-v1.2.0 `[accounts.NAME.folder.alias]` sub-section is silently ignored.
- With Gmail, the wrong alias syntax causes save-to-Sent to fail after SMTP delivery succeeds, making `himalaya message send` exit non-zero; retrying the command resends mail, producing duplicate emails to recipients.
- Folder aliases are required whenever server folder names differ from canonical names (inbox/sent/drafts/trash); Gmail `[Gmail]/Sent Mail` mapping is in references/configuration.md.
- Hermes integration: reading/listing/searching/moving/deleting work via the terminal tool; composing/replying/forwarding recommended via piped input (`cat << EOF | himalaya template send`).
- Interactive `$EDITOR` mode works with pty=true plus background and process tools; `himalaya account configure` requires PTY mode.
- Use `--output json` for structured, programmatically parseable output.
- Common commands seen: `himalaya folder list`, `himalaya envelope list`, `himalaya envelope list --folder "..."`.
- Related references: references/configuration.md (config + auth) and references/message-composition.md (MML syntax).

## Concepts
- Himalaya CLI
- IMAP/SMTP configuration
- folder aliases
- TOML configuration
- MML message composition
- terminal email client
- PTY interactive mode
- Gmail Sent Mail mapping

## Files
- `references/himalaya.md`
- `~/.config/himalaya/config.toml`
- `references/configuration.md`
- `references/message-composition.md`

_Importance: 4 · Confidence: 1_
