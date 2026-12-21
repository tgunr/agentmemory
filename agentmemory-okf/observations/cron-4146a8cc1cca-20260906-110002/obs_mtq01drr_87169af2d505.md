---
type: CommandRun
title: Timestamp write to ~/.hermes dotfile blocked pending approval
description: Post-tool-call hook recorded a security-gated terminal command
resource: agentmemory://observation/obs_mtq01drr_87169af2d505
tags: ["security scan / approval gate", "dotfile overwrite restriction", "shell output redirection", "email triage workflow", "UTC timestamp marker", "commandrun"]
timestamp: 2026-09-06T16:01:22.927735+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_110002
importance: 3
confidence: 1
---
# Summary

The email-triage workflow attempted to write a UTC timestamp marker to ~/.hermes/email-triage-lastrun.txt, but the terminal security scanner held the command for approval because it redirects into a home-directory dotfile. The write has not executed yet; the user must approve it (permanently is allowed) or the workflow should use an alternative write mechanism.

## Facts
- Command: date -u +"%Y-%m-%dT%H:%M:%SZ" > ~/.hermes/email-triage-lastrun.txt
- Purpose: record a UTC ISO-8601 timestamp for the email-triage last-run marker
- Status: pending_approval (approval_pending: true), exit_code -1, no output
- Security scan flagged [HIGH] "Dotfile overwrite detected" — output redirect to a dotfile in home directory could overwrite shell configuration
- Pattern key: tirith:dotfile_overwrite; smart_denied: false; allow_permanent: true
- Target path is ~/.hermes/email-triage-lastrun.txt (Hermes state file, not a shell rc file)

## Concepts
- security scan / approval gate
- dotfile overwrite restriction
- shell output redirection
- email triage workflow
- UTC timestamp marker

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 3 · Confidence: 1_
