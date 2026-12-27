---
type: CommandRun
title: Himalaya mail version check and default inbox envelope listing
description: Cron task 4146a8cc1cca checking the default mailbox with the Himalaya CLI
resource: agentmemory://observation/obs_my1v9za2_371d44e7f5e0
tags: ["Himalaya CLI", "mail envelope listing", "IMAP", "cron email monitoring", "commandrun"]
timestamp: 2026-12-24T18:00:09.434179+00:00
source: agentmemory
session_id: local-3b256b462771ad53e0d6328bda03068353ee494c1592477e63479a806bbd2cc2
importance: 2
confidence: 1
---
# Summary

A cron job ran the Himalaya mail client to verify its installation and list the latest 15 envelopes in the default account. The command succeeded and exposed a mixed inbox of promotional mail, shipping/payment notifications, and possible account-security phishing-style messages. The listing is useful for triage but does not by itself confirm any message legitimacy.

## Facts
- Himalaya version is v2.1.0, built for macOS aarch64, with features including smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir.
- The command ran /opt/homebrew/bin/himalaya --version followed by himalaya envelope list --account default --page-size 15 and exited 0 in 1698 ms with no error.
- The default account returned 15 envelopes with IDs 370163 through 370177.
- Most recent message is ID 370177: "👑 VIP pick: Oral-B iO10" from Dental Care, dated 2026-12-24 17:42+00:00, size 86.84 KiB.
- Other recent items include marketing emails from VEVOR, MoreBeer, Kickstarter, Product Hunt, and MakeLoveNotPorn, plus T-Mobile order/payment/pickup notifications and two USAA debit alerts.
- Mailbox also contains an Apple iCloud sign-in alert for an iPhone 18 Pro and a T-Mobile USA "SUCCESS: Your SIM has been changed" message, which resemble account-security notices and warrant caution.

## Concepts
- Himalaya CLI
- mail envelope listing
- IMAP
- cron email monitoring

_Importance: 2 · Confidence: 1_
