---
type: CommandRun
title: himalaya folder list fails with unrecognized subcommand
description: Terminal command to list email folders for default and gmail accounts
resource: agentmemory://observation/obs_mxua1tnm_0f3e112afbdc
tags: ["himalaya CLI", "email folder listing", "command-line subcommand error", "commandrun"]
timestamp: 2026-12-19T10:31:33.730852+00:00
source: agentmemory
session_id: local-9c1f182b0ecd67359b627a3631fda2d02eaf5c26648a9a24ae83117931472d8b
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email folders using himalaya CLI for both 'default' and 'gmail' accounts. The 'folder' subcommand is not recognized by himalaya, causing both invocations to print usage information and fail. This indicates the expected CLI syntax or available subcommands differ from the actual himalaya installation.

## Facts
- Command: export PATH=/opt/homebrew/bin:$PATH; himalaya folder list --account default; himalaya folder list --account gmail
- Both accounts returned: error: unrecognized subcommand 'folder'
- himalaya CLI does not recognize the 'folder' subcommand
- Exit code 0, duration 513ms, status ok despite himalaya usage errors

## Concepts
- himalaya CLI
- email folder listing
- command-line subcommand error

_Importance: 4 · Confidence: 1_
