---
type: CommandRun
title: Displayed Himalaya CLI help and command list
description: Ran himalaya --help successfully to inspect available email-management commands and options.
resource: agentmemory://observation/obs_mtsneg26_f8cef7ebc698
tags: ["Himalaya CLI", "email management", "command structure", "JSON output", "commandrun"]
timestamp: 2026-09-08T12:30:55.937858+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_073011
importance: 1
confidence: 1
---
# Summary

The terminal command himalaya --help printed the CLI overview, including all top-level email-management subcommands and global options. This establishes the available command surface and output/configuration options for later use. The exit status was 0, so the help retrieval succeeded.

## Facts
- himalaya is a command-line tool for managing email.
- Top-level commands include account, folder, envelope, flag, message, attachment, template, manual, completion, and help.
- The -c/--config option overrides the configuration file path and supports HIMALAYA_CONFIG.
- The -o/--output option accepts plain or json, with plain as the default.
- --debug and --trace enable verbose logging via RUST_LOG settings.
- The command exited with code 0 and no error output.

## Concepts
- Himalaya CLI
- email management
- command structure
- JSON output

_Importance: 1 · Confidence: 1_
