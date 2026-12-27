---
type: FileRead
title: Read carltoncrafted-website SKILL.md
description: Operational guide for live carltoncrafted.com maintenance
resource: agentmemory://observation/obs_mxm27m29_fcac8f071dec
tags: ["Apache vhost docroot verification", "PHP design gallery", "preview-mode state synchronization", "Samba mount access", "fileread"]
timestamp: 2026-12-13T16:29:57.489021+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 7
confidence: 1
---
# Summary

Loaded the carltoncrafted-website skill documenting where the live site lives and how to edit it safely. It establishes the real docroot, warns against the legacy RapidWeaver tree, and details the design gallery's three-part preview-mode state that must stay in sync. Files are untracked so backups are required before edits.

## Facts
- Production docroot: pve.local /alpha/sites/cc; Apache vhost /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf with DocumentRoot /alpha/sites/cc
- Mac/Samba path: /Volumes/alpha/sites/cc; SSH: ssh root@10.1.2.1 (root only; davec has no home dir)
- /www/html/cc on pve is OLD RapidWeaver site, NOT docroot; /Volumes/www/html/ mirrors legacy tree — verify docroot first
- Design library: pve /beta/design/Laser/Panels/Categories mounted at /Volumes/design, read directly by gallery
- Design gallery is /designs/index.php: ~600-line self-contained PHP, untracked in git (copy to /tmp before editing)
- Preview styles: Black on white (original), Gold on black (gold), Solid inlay, Random inlay
- Preview-mode state lives in three places that must agree: grid radio group, dialog radio group, hidden <select id="previewMode"> with selected option
- Inlay color picker visible only for solid/random modes; random color assignment deterministic from per-design seed; shuffle advances variation counter
- Output was truncated; front page structure section in index.php not fully captured

## Concepts
- Apache vhost docroot verification
- PHP design gallery
- preview-mode state synchronization
- Samba mount access

## Files
- `SKILL.md`

_Importance: 7 · Confidence: 1_
