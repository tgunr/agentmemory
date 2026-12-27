---
type: CommandRun
title: Hermes skill install flagged DANGEROUS by security scan
description: hermes skills install macos-disk-cleaner
resource: agentmemory://observation/obs_mxvqe1ap_e140bd4ed945
tags: ["hermes skills install", "security scan", "skill quarantine", "destructive rm -rf commands", "危险技能扫描", "commandrun"]
timestamp: 2026-12-20T10:56:43.534358+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 7
confidence: 1
---
# Summary

The user attempted to install the hermes skill macos-disk-cleaner. The skill was fetched and quarantined, then a security scan marked it DANGEROUS due to numerous destructive rm -rf commands targeting system caches, npm cache, and Trash, plus exfiltration risks involving SSH keys and sudo-based privilege escalation. The installation was blocked by the quarantine/security scan mechanism.

## Facts
- Command: hermes skills install macos-disk-cleaner 2&>1
- Skill resolved: macos-disk-cleaner (@wusuiling-if/macos-disk-cleaner/community)
- Quarantined to: .hub/quarantine/macos-disk-cleaner-k954ku01/macos-disk-cleaner
- Scan verdict: DANGEROUS
- CRITICAL destructive findings: sudo rm -rf /Library/Caches/*, rm -rf ~/.npm/_npx, rm -rf ~/.Trash/* in SKILL.md and references
- HIGH exfiltration findings: access to ~/.ssh SSH keys in references/safety_rules.md and references/cleanup_targets.md
- MEDIUM findings: privilege escalation via sudo and subprocess execution

## Concepts
- hermes skills install
- security scan
- skill quarantine
- destructive rm -rf commands
- 危险技能扫描

## Files
- `.hub/quarantine/macos-disk-cleaner-k954ku01/macos-disk-cleaner`
- `SKILL.md`
- `references/safety_rules.md`
- `references/cleanup_targets.md`
- `skill-card.md`
- `scripts/cleanup_report.py`

_Importance: 7 · Confidence: 1_
