---
type: CommandRun
title: bw is a Perl whois script, not Bitwarden CLI
description: Diagnostic check of bw resolution and Bitwarden installation on the host
resource: agentmemory://observation/obs_mue0wy2f_ce554947c700
tags: ["Bitwarden CLI", "Perl whois script", "PATH resolution", "Homebrew", "npm global packages", "commandrun"]
timestamp: 2026-09-23T11:32:23.794290+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 3
confidence: 1
---
# Summary

The command checked what `bw` resolves to and whether any Bitwarden tooling is installed. It revealed that bw is an old Perl whois client, so scripts assuming the Bitwarden CLI would fail unless an explicit path is used.

## Facts
- /Users/davec/bin/bw is a Perl script (shebang #!/usr/bin/perl -Tw) titled BW whois, copyright 1999-2003 William E. Weinman
- PATH order has /Users/davec/bin at position 4, after /Users/davec/.bun/bin, /opt/anaconda3/bin, and /usr/local/opt/gettext/bin
- No bw binary exists at /usr/local/bin/bw or /opt/homebrew/bin/bw
- No Homebrew formula or global npm package for bitwarden was found
- No /Applications/Bitwarden.app desktop app is installed

## Concepts
- Bitwarden CLI
- Perl whois script
- PATH resolution
- Homebrew
- npm global packages

## Files
- `/Users/davec/bin/bw`

_Importance: 3 · Confidence: 1_
