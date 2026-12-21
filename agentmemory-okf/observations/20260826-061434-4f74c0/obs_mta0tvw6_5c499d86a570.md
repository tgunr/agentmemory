---
type: file_edit
title: Add quick_commands and YAML partial-read warnings to Hermes config skill
description: Reference doc for /Users/davec/.hermes/skills/configuration/hermes-config-layering
resource: agentmemory://observation/obs_mta0tvw6_5c499d86a570
tags: ["Hermes config layering", "quick_commands", "profile inheritance", "YAML patch safety", "hermes config set", "file_edit"]
timestamp: 2026-08-26T11:39:13.971591+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 6
confidence: 1
---
# Summary

The patch extended a Hermes configuration reference skill with operational guidance for quick_commands reconciliation and a hard warning against patching YAML from partial reads. The new content documents a real 2026-08-26 corruption incident where deleting a skills header orphaned external_dirs under quick_commands. This matters because agent edits to config YAML can silently break skill loading unless full-file reads and post-edit YAML validation are enforced.

## Facts
- Appended new section 6 (quick_commands reconciliation) and section 7 (never patch YAML from a partial read) to editing-config-yaml.md
- Section 6 explains that a slash command working for some sizes but not others usually means it lives in a config file the chat is not reading; Hermes reads the active profile's config.yaml, with root being the implicit default profile when no sticky profile is set
- quick_commands is not inherited across profiles; each profile carries its own full quick_commands block, so adding a command to profiles/default/ only works if the chat runs under the default profile
- Recommended way to add a global quick command: hermes config set quick_commands.<name> '{"type": "exec", "command": "..."}'; direct edits to the global file are guard-blocked
- Section 7 records that on 2026-08-26 a patch with old_string ending at a skills: boundary (partial read) deleted the skills header, leaving external_dirs dangling under quick_commands and silently removing the skills section
- Required practice: read the full file before any patch, then validate with python3 -c "import yaml; yaml.safe_load(open(path))" plus a structural assertion such as c['skills']['external_dirs'] existing and not nested under the wrong parent; re-insert missing parent keys with a targeted patch if a dangling child appears

## Concepts
- Hermes config layering
- quick_commands
- profile inheritance
- YAML patch safety
- hermes config set

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-config-layering/references/editing-config-yaml.md`

_Importance: 6 · Confidence: 1_
