---
type: Error
title: SSH TCC inspection blocked: user consent timeout
description: Command to inspect Apple TCC.db via SSH timed out after 10 minutes without user approval
resource: agentmemory://observation/obs_my1jgezq_68361e4c4a02
tags: ["Apple TCC (Transparency, Consent, and Control)", "user consent timeout", "SSH remote command execution", "TCC.db", "error"]
timestamp: 2026-12-24T12:29:14.342020+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A terminal command attempting to SSH into mini.local and list Apple TCC (Transparency, Consent, and Control) database files was blocked because the user did not provide consent within 10 minutes. The system explicitly forbids retrying, rephrasing, or attempting the same outcome via alternative commands, requiring the workflow to pause and await user response before any further action.

## Facts
- Tool: terminal; command: ssh mini.local 'ls -la "$HOME/Library/Application Support/com.apple.TCC/" 2>&1; ls -la "$HOME/Library/Application Support/com.apple.TCC/TCC.db" 2>&1; sudo -n ls -la "$HOME/Library/Application Support/com.apple.TCC/" 2>&1'
- Duration: 601179 ms (~10 minutes); exit_code: -1; status: blocked; is_error: true
- Block reason: command timed out without user response; user did NOT consent; do not retry, rephrase, or attempt same outcome via different command
- Task ID: run_a8648240c08a43c5964870262840e1e0; Tool call ID: call_0c64b7410c12769c8a351610
- Target path: $HOME/Library/Application Support/com.apple.TCC/TCC.db on mini.local

## Concepts
- Apple TCC (Transparency, Consent, and Control)
- user consent timeout
- SSH remote command execution
- TCC.db

## Files
- `$HOME/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 4 · Confidence: 1_
