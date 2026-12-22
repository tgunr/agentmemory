---
type: CommandRun
title: himalaya message read help output
description: Inspected himalaya CLI usage for reading a message and its MIME parts
resource: agentmemory://observation/obs_mxvnbvvo_f7ad87bd9214
tags: ["Himalaya CLI", "email message reading", "MIME parsing", "RFC 5322", "CLI options", "commandrun"]
timestamp: 2026-12-20T09:31:04.339556+00:00
source: agentmemory
session_id: local-3232463f20ecce6aaf2b1c993a297d831758707aec451fb816612e4139e63e4f
importance: 2
confidence: 1
---
# Summary

The agent checked himalaya's `message read` help to learn how to read email messages and identify MIME part IDs for attachment downloads. The command succeeded but `head -40` truncated the help, so later configuration details are incomplete. This knowledge supports future CLI use for message reading and attachment extraction.

## Facts
- Ran `/opt/homebrew/bin/himalaya message read --help 2>&1 | head -40` with exit code 0; output was limited to the first 40 lines.
- Usage is `himalaya message read [OPTIONS] <ID>`, where `<ID>` is the message identifier.
- `himalaya message read` reads a message from the active account using a built-in flag reader.
- It prints a minimal header block with Date, From, To, Cc, and Subject, then walks MIME parts and prints a one-line summary per part with its Content-* headers and decoded contents of plain-text parts.
- An HTML part is shown as a summary only unless it is the message's sole text part, in which case its markup is printed.
- Each part summary is prefixed with the part's [ID], its position in the message; this is the same id reported by `attachments list` and is passed to `attachments download <ID>`.
- `--raw` dumps the original RFC 5322 bytes to stdout; with the global `--json` flag those bytes are emitted as a JSON `{ "message": "…" }` string to keep output valid JSON.
- `--json` emits the full parsed message as JSON.
- `--seen` marks the message as seen while reading; without it, the seen state is left untouched.
- `-m, --mailbox <NAME>` looks up the mailbox against `[mailbox.alias]` case-insensitively, accepts raw backend-native ids and returns them verbatim when no alias matches, and omits to fall back to the id mapped to the `inbox` alias.
- `-c, --config <PATH>` overrides the default configuration path; paths are shell-expanded then canonicalized if applicable, and other paths are merged with the first one, allowing separation of public config from additional config (help output was truncated here).

## Concepts
- Himalaya CLI
- email message reading
- MIME parsing
- RFC 5322
- CLI options

_Importance: 2 · Confidence: 1_
