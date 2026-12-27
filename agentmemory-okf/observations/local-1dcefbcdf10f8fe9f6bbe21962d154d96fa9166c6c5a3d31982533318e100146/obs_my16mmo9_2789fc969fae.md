---
type: CommandRun
title: Himalaya mail CLI version and mailbox envelope listing
description: Terminal command inspected himalaya v2.1.0 and default/gmail account envelopes
resource: agentmemory://observation/obs_my16mmo9_2789fc969fae
tags: ["himalaya mail CLI", "email envelope listing", "mail account enumeration", "cron syncoid backup notifications", "macOS aarch64", "commandrun"]
timestamp: 2026-12-24T06:30:09.225330+00:00
source: agentmemory
session_id: local-1dcefbcdf10f8fe9f6bbe21962d154d96fa9166c6c5a3d31982533318e100146
importance: 2
confidence: 1
---
# Summary

A terminal command checked the installed himalaya mail CLI version and listed recent envelopes for the default and Gmail accounts. It confirmed himalaya v2.1.0 on macOS arm64 and exposed a default mailbox mix of monitoring alerts, cron backup cleanup notifications, and marketing or newsletter email. The output was truncated before the complete listing and Gmail results could be reviewed.

## Facts
- The command ran /opt/homebrew/bin/himalaya --version and reported himalaya v2.1.0 built for macos aarch64 with features +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir; git revision was unknown.
- The command requested himalaya envelope list --account default --page-size 15 and himalaya envelope list --account gmail --page-size 15, separated by a gmail marker.
- The visible default account listing returned recent envelope IDs from 370126 through 370112, including subjects, senders, dates, and sizes, with output truncated before the full page and Gmail results.
- Notable default messages included Sanoid/Syncoid monitoring warnings and critical issues from root, and cron syncoid-runner cleanup notifications for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, and beta/zips from davec@carltontc.com.
- Other visible default messages included marketing and newsletter items from Affinity, ACME DOLL, Beamer for Mac, Softorino Inc., Houston Chronicle, Robinhood, USAA, Cornell Lab, and Onefinity CNC Forum.
- Status was ok with no error message; the Gmail account output was not visible because the observation output was truncated.

## Concepts
- himalaya mail CLI
- email envelope listing
- mail account enumeration
- cron syncoid backup notifications
- macOS aarch64

_Importance: 2 · Confidence: 1_
