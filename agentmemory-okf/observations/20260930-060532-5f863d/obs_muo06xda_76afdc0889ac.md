---
type: file_edit
title: Convert shell_init_files to YAML list in 5 Hermes profile configs
description: Batch patch replacing inline-string flow list with block sequence across cc, designer, develop, personal, shop
resource: agentmemory://observation/obs_muo06xda_76afdc0889ac
tags: ["YAML block sequence", "config patching", "shell_init_files", "Hermes profiles", "scheme migration", "file_edit"]
timestamp: 2026-09-30T11:09:51.594582+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

A Hermes execute_code script corrected a YAML schema mistake where shell_init_files was written as a quoted inline string instead of a proper list. The block-sequence form was applied to the cc, designer, develop, personal, and shop profiles, and each file was read back to confirm the old string form was gone and the list form is present. This ensures the profile_cwd_sync.sh init hook is parsed as a list item by all five profiles.

## Facts
- Patched 5 files: /Users/davec/.hermes/profiles/{cc,designer,develop,personal,shop}/config.yaml
- Old form: shell_init_files: '["/Users/davec/.hermes/scripts/profile_cwd_sync.sh"]' (inline single-quoted string)
- New form: block sequence shell_init_files: with "    - /Users/davec/.hermes/scripts/profile_cwd_sync.sh"
- auto_source_bashrc: true preserved as the following line in the patch anchor
- patch() returned True for all 5 profiles
- Verification: "shell_init_files: '[" absent (has-string False) and list form present (has-list True) in all 5 files
- 10 tool calls made (5 patch + 5 read_file), exit_code 0, duration 3.56s, output not truncated
- Script used hermes_tools patch and read_file in session kernel mode

## Concepts
- YAML block sequence
- config patching
- shell_init_files
- Hermes profiles
- scheme migration

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/designer/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/scripts/profile_cwd_sync.sh`

_Importance: 5 · Confidence: 1_
