---
type: CommandRun
title: Explore himalaya message CLI
description: Checking help documentation for message management
resource: agentmemory://observation/obs_mxnywsnr_a973ba4a8e5f
tags: ["CLI message management", "MIME parts", "RFC 5322", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T00:33:06.327736+00:00
source: agentmemory
session_id: local-63ef0e08c64efce856783310363a6b6ed2855b0b4c19d5146dffdd0408066ed2
importance: 3
confidence: 1
---
# Summary

The user executed help commands for `himalaya message` and `himalaya message read` to understand the available subcommands and output formats. This establishes the capability to read, compose, and parse email messages via the CLI.

## Facts
- himalaya is a CLI tool for managing messages via a shared API.
- Messages consist of headers (key-value) and a body (MIME parts).
- `himalaya message read` provides a minimal header block and walks MIME parts.
- `himalaya message read` supports `--raw` for RFC 5322 bytes and `--json` for full parsed output.
- MIME part IDs reported by `read` are compatible with `attachments download <ID>`.

## Concepts
- CLI message management
- MIME parts
- RFC 5322
- himalaya CLI

_Importance: 3 · Confidence: 1_
