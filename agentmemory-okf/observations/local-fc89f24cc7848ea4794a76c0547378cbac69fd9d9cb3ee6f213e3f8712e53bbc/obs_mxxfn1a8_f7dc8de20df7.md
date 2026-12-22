---
type: CommandRun
title: Himalaya message read CLI help retrieved
description: Terminal command inspected himalaya message read usage and options
resource: agentmemory://observation/obs_mxxfn1a8_f7dc8de20df7
tags: ["himalaya CLI", "mail message reading", "MIME parts", "RFC 5322 raw mail", "attachments", "command-line options", "commandrun"]
timestamp: 2026-12-21T15:31:20.000961+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 2
confidence: 1
---
# Summary

A terminal command retrieved help for himalaya message read. The output documents mail reading, MIME part inspection, attachment ID usage, and raw/json/seen/mailbox/config options. This is useful for scripting message inspection and attachment downloads.

## Facts
- Ran cd /tmp and /opt/homebrew/bin/himalaya message read --help, piped through head -40, with exit code 0.
- himalaya message read reads a message from the active account and prints a minimal header block with Date, From, To, Cc, and Subject.
- It walks MIME parts and prints a one-line summary per part with Content headers and decoded contents for plain-text parts; HTML is shown as a summary unless it is the sole text part, then markup is printed.
- Each part is prefixed by an ID matching the position used by attachments list and accepted by attachments download.
- --raw dumps original RFC 5322 bytes; --json emits the full parsed message as JSON; with global --json, --raw output is wrapped in a JSON object with a message field.
- --seen marks the message as seen, while omitting it leaves seen state untouched.
- -m/--mailbox NAME is looked up in mailbox.alias case-insensitively, accepts raw backend-native ids when no alias matches, and defaults to the inbox alias when omitted; -c/--config PATH overrides the config path, shell-expands and canonicalizes paths, and merges with the first config.

## Concepts
- himalaya CLI
- mail message reading
- MIME parts
- RFC 5322 raw mail
- attachments
- command-line options

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
