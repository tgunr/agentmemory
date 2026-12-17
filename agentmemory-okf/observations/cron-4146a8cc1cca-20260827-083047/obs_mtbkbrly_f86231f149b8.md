---
type: CommandRun
title: Check himalaya version and envelope listing
description: Verifying installed version and testing CLI command syntax
resource: agentmemory://observation/obs_mtbkbrly_f86231f149b8
tags: ["CLI argument parsing", "himalaya email client", "imap", "commandrun"]
timestamp: 2026-08-27T13:32:47.107235+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_083047
importance: 4
confidence: 1
---
# Summary

Attempted to verify the installation and functionality of the himalaya email client. The version check succeeded, but the envelope listing failed because the CLI parser incorrectly treated the --max flag as part of the search query.

## Facts
- himalaya version is v1.1.0
- Build: macos aarch64 with features: +smtp, +wizard, +pgp-commands, +imap, +maildir, +sendmail
- Command `himalaya envelope list --max 5` failed with a parsing error
- The error indicates `--max 5` was interpreted as a search query instead of an option

## Concepts
- CLI argument parsing
- himalaya email client
- imap

_Importance: 4 · Confidence: 1_
