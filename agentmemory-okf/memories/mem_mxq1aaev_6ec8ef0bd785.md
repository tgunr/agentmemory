---
type: Fact
title: # Configure Gmail sendmail relay on local macOS host(s)

source: hermes
session_
description: # Configure Gmail sendmail relay on local macOS host(s)

source: hermes
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
resource: hermes://session/local-d466035dfd1a
resource: agentmemory://memory/mem_mxq1aaev_6ec8ef0bd785
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_931bf912"]
timestamp: 2026-12-16T11:14:56.338Z
source: agentmemory
strength: 7
---
# Content

# Configure Gmail sendmail relay on local macOS host(s)

source: hermes
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
resource: hermes://session/local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937

# Conversation

- **Session ID:** `local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T15:57:33Z
- **Ended:** 2026-12-15T16:38:54Z
- **Messages:** 133
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_931bf912`
- **Tokens:** 96086 in / 98231 out

---

### 👤 User — 2026-12-15T15:57:43Z

# Kanban task t_931bf912: Configure Gmail sendmail relay on local macOS host(s)

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_931bf912

## Body
Goal: make the standard sendmail interface on each reachable local Mac (at minimum the machine this agent runs on) deliver mail through Gmail, without breaking the existing morning-briefing mail routine.
Steps:
- Inspect existing mail setup first (Postfix config, ~/.msmtprc, /etc/msmtprc, Homebrew msmtp). If a working Gmail relay already exists, reuse it and back up configs instead of overwriting.
- Follow the parent plan. Typical: brew install msmtp; create ~/.msmtprc with defaults auth on, tls on, tls_starttls on, host smtp.gmail.com, port 587, user davec@carltontc.com, password from app password 'ornv aejw azqe riqc' (spaces may be stripped), from davec@carltontc.com; chmod 600. Ensure a sendmail shim exists (symlink in /usr/local/bin or PATH precedence) or configure Postfix relayhost=[smtp.gmail.com]:587 with sasl_passwd.
- Test: printf 'To: admin@carltontc.com\nSubject: macOS mail test <hostname>\n\nTest from <hostname>\n' | sendmail -t ; use sendmail -v or msmtp --debug to inspect failures. Record the Message-ID.
Acceptance: test command exits 0 with no auth/TLS errors, message sent to admin@carltontc.com, and the report lists host(s) changed, config path (not the secret), exact test command, output tail, and Message-ID.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_7634bf1a (completed just now)
Plan written for Gmail SMTP (smtp.gmail.com:587 STARTTLS, 465 fallback, AUTH required, From davec@carltontc.com). Tooling split by host: pve.root keeps its already-active Postfix with SASL relayhost (msmtp would conflict with Postfix and PVE notifications); mini uses Homebrew msmtp invoked explicitly, because Apple's /usr/sbin/sendmail is an unconfigured Postfix that cannot relay. No host config changed; probes were read-only.
_metadata_: `{"blockers": ["Write to pveroot/AGENTS.md (dossier says Debian 12 / PVE 8.2.7; live is trixie / 9.2.24) was blocked by the protected-file approval gate with no user response. Needs user approval to correct."], "decisions": ["pve.root: Postfix relayhost with SASL (Postfix 3.10.13 already installed and active; do not install msmtp there)", "mini: brew msmtp 1.8.34 invoked as /opt/homebrew/bin/msmtp -a gmail -t; do not rely on /usr/sbin/sendmail (Apple Postfix, not running, no relayhost)", "Credential rule: app password only in 0600 file (/etc/postfix/sasl_passwd on pve.root, ~/.msmtprc on mini)"], "hotspot": null, "plan_file": "/Users/davec/.hermes/kanban/workspaces/t_7634bf1a/gmail-smtp-plan.md", "verified_live": {"mini": "macOS 27.0, /usr/sbin/sendmail present (Apple Postfix), msmtp not installed, smtp.gmail.com 587 and 465 reachable", "pve.root": "Debian 13 trixie, pve-manager 9.2.24, kernel 7.0.14-26-pve, postfix active, relayhost empty, inet_interfaces loopback-only, smtp.gmail.com 587 and 465 reachable"}, "worker_session_id": "local-1a6470f9520f16e7a71c29dcfff2786eb52469f7179967f499fcb97cfcb6edbe"}`

## Recent work by @default
- t_c99e3677 — Publicize web site to local market place (2026-12-15 09:40, 17m ago): Consolidated the four upstream deliverables into local-marketplace-publicity-master-list.md: a ranked master list of 19 channels (9 NOW, 8 LATER, 2 SKIP) covering 
