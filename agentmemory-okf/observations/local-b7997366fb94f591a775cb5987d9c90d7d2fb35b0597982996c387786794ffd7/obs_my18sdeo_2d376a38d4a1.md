---
type: CommandRun
title: Himalaya mail commands failed with flag and subcommand errors
description: Cron task tried to list Gmail All Mail envelopes and check spam/trash folders using the himalaya CLI
resource: agentmemory://observation/obs_my18sdeo_2d376a38d4a1
tags: ["himalaya CLI mail client", "mail folder listing", "CLI usage error / unrecognized subcommand", "cron automation", "Gmail IMAP folders", "commandrun"]
timestamp: 2026-12-24T07:30:36.384617+00:00
source: agentmemory
session_id: local-b7997366fb94f591a775cb5987d9c90d7d2fb35b0597982996c387786794ffd7
importance: 3
confidence: 1
---
# Summary

A cron automation attempted to inspect Gmail folders (All Mail plus spam/trash) with the himalaya CLI, but both invocations failed on syntax: envelope list rejected --folder and folder listing used an unrecognized subcommand. Since the shell still exited 0, the workflow may silently treat the failed check as successful and needs corrected flags or subcommand names.

## Facts
- Command ran in /tmp with /opt/homebrew/bin/himalaya, using account "default", page-size 8, and the [Gmail]/All Mail folder for envelope listing; output showed "Usage: himalaya envelope list --account <NAME> --page-size <N>", indicating --folder is not accepted by that subcommand.
- The second command "himalaya folder list --account gmail" failed with "error: unrecognized subcommand 'folder'", so this himalaya build has no folder subcommand used that way.
- Shell exit_code was 0 and tool status was ok despite both himalaya errors, masking failure via pipe/tail and the pipeline's last exit status; harness recorded no error_message.
- Command duration was 219 ms and tool_call_id was call_2f6d0e20287fe484cad8acf1 under cron task cron:4146a8cc1cca:8b1991e5bac645cd838d78cafc45eb15.

## Concepts
- himalaya CLI mail client
- mail folder listing
- CLI usage error / unrecognized subcommand
- cron automation
- Gmail IMAP folders

_Importance: 3 · Confidence: 1_
