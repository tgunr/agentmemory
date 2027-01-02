---
type: Fact
title: URL Scam Evaluation — Abacus ChatLLM session, 2026-01-30
source: abacus | sessio
description: URL Scam Evaluation — Abacus ChatLLM session, 2026-01-30
source: abacus | session: abacus:49be479df | date: 2026-01-30 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatll
resource: agentmemory://memory/mem_myd511rg_c6febe8d8a25
tags: ["abacus", "conversation", "chatllm", "abacus-session:49be479df", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:18:32.133Z
source: agentmemory
strength: 7
---
# Content

URL Scam Evaluation — Abacus ChatLLM session, 2026-01-30
source: abacus | session: abacus:49be479df | date: 2026-01-30 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_2_THINKING, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/49be479df.json | transcript: /home/davec/data/abacus-export/normalized/markdown/49be479df.md
record-sha256: 49c50234 237007a5 0ffa787b 4a4d83a0 bff5a993 0e82f9c2 dc8abd77 55e55680 | content-sha256: 66890757 81984821 c6e18b60 5c76131c 793facf6 cda40c6a e44bf96b 7d41d885
USER [2026-01-30 13:52:32]: Is this URL a scam site? https://tahuo.seddwsfe.com:8443/

ASSISTANT [2026-01-30 13:53:33]: ### What I can tell from the URL alone

I can’t confirm “scam” with certainty from public reputation data right now (my attempt to load the site failed, and web results don’t show any clear reports about this specific hostname). But **this URL is definitely high-risk / unusual**, and you should treat it as suspicious unless you *know exactly* why you’re being sent there.

Red flags:

- **Random-looking subdomain + domain**: `tahuo.seddwsfe.com` doesn’t resemble a known brand/organization.
- **Non‑standard HTTPS port `:8443`**: Port `8443` is commonly used for **admin panels** or internal services rather than public user sites. (It’s widely used as an alternate HTTPS port.) See e.g. general discussion of `8443` as “HTTPS Alt” in port references like [ScaniteX’s overview](https://scanitex.com/en/resources/ports/tcp/8443) and how some admin tools deliberately run on `8443` (example context in [Cloudflare Community](https://community.cloudflare.com/t/changing-a-https-url-from-port-8443-to-443/420258)).
- **It wasn’t reachable via my fetch** (could be down, geo/IP-blocked, or intentionally restricted). That’s not proof of a scam, but it’s consistent with sketchy infrastructure too.

### What you should do (safe checks)

1. **Do not enter any credentials or payment info** on that page.
2. If you already opened it, **don’t download anything** it prompts you to install.
3. Check *why* you got the link:
   - Was it in an email/SMS/DM? If so, what did it claim (delivery issue, account locked, invoice, etc.)?
4. If you must investigate, do it safely:
   - Open it in a **private window** with **no saved logins**, ideally on a secondary device.
   - Click the padlock → inspect the **TLS certificate**: does it clearly identify a real company you trust, and does the domain match exactly?
5. If you entered a password there:
   - **Change that password immediately** on the real site (by navigating there yourself, not via the link).
   - If you reused the password elsewhere, change it there too.
   - Enable **2FA**.

### Quick question (to give you a stronger yes/no)
Where did you get this link (email/text/app), and what was it asking you to do (login, “verify”, pay, download)? If you paste the message text (remove personal info), I can assess the scam likelihood much more accurately.

USER [2026-01-30 13:54:09]: came in an email

ASSISTANT [2026-01-30 13:54:24]: ### Likely phishing / malicious link (given it arrived via email)

A random-looking subdomain on a non-standard HTTPS port (`:8443`) is a common pattern for credential-harvest pages or malware delivery—especially when it’s not associated with a known brand and isn’t easily verifiable.

### What to do right now (safe steps)

1. **Do not click it again** (and don’t enter credentials / download anything).
2. **If you already clicked:**
   - **Do not type anything** into the site.
   - Close the tab, and run a quick malware scan (Windows Defender / your endpoint tool).
   - If you entered a password, **change it immediately** (and anywhere you reused it) and enable **MFA**.

3. **Check the email for red flags**
   - Urgency (“account will be closed”), threats, payment/parcel/HR docs, “view document” prompts.
   - Sender display name mismatching the actual address.
   - Reply-to address differs from From.
   - Poor grammar, odd formatting, unexpected attachment.

4. **Verify the link without visiting it**
   - On desktop email clients, **hover** to see the real URL.
   - If you must inspect further, use a safe analysis service in a browser (don’t run downloads):
     - VirusTotal URL check
     - urlscan.io
   (These can still leak the URL to third parties, but are far safer than visiting directly.)

### If you paste details, I can assess more precisely
Copy/paste **just this info** (remove personal data):

- The **From** email address (or domain only)
- The **Subject**
- The exact **text** of the email (or screenshot)
- Any other links or attachment names
- What it was asking you to do (login, pay, open a “secure document”, etc.)

### Advanced (best signal): email headers
If you can, paste the **email headers** (especially `Return-Path`, `Received`, `Reply-To`, `DKIM`, `SPF`, `DMARC`). Those often make it obvious whether the sender is spoofed.

Tell me: what did the email claim (invoice, package delivery, “document shared”, account security, etc.)?

USER [2026-01-30 13:56:22]: Return-path: <avisosit@elmosca.es>
Original-recipient: rfc822;davec@mac.com
Received: from p00-icloudmta-smtpin-us-west-2a-100-percent-27 by p143-mailgateway-smtp-5d888f8f7-p8rwj (mailgateway 2544B77)
	with SMTP id 9597bae3-a269-475b-a042-142572eb9d11 
	for <davec@mac.com>; Fri, 30 Jan 2026 13:30:20 GMT
X-Apple-MoveToFolder: INBOX 
X-Apple-Action: MOVE_TO_FOLDER/INBOX
X-Apple-UUID: 9597bae3-a269-475b-a042-142572eb9d11
Received: from MRWPR03CU001.outbound.protection.outlook.com (mail-francesouthazon11021141.outbound.protection.outlook.com [40.107.130.141])
	by p00-icloudmta-smtpin-us-west-2a-100-percent-27 (Postfix) with ESMTPS id 40C76C0009D
	for <davec@mac.com>; Fri, 30 Jan 2026 13:30:15 +0000 (UTC)
X-ICL-Info: GAtbRFYDBVFFSlJFSwMFUFUKE0oQVV8PERgKG1hDXxJITVZZSQABTERKVllJBAdCEB1bFg5ZRQ0GEBI3HVxbDQYaB1kdQxYEEUQDGxVfRQEUVwMEWEJVXxEYEBIbcFsDFlcFGBUQXgcZFls6KmdmMEVKJSJIAAdMGgwSFRdFWAZbCRQYDFVVFhwWCFkXRUIOGhYNWRtfW0IFDRRKFVFfDlgfFBYWU1MRGgwSHxlKWQxESFZFSQECU1sWEwMaX0MMEVcWBRdEUwEBEAkZVl9DFhkWCRxWU1kPVR0CSh1cWw0GGgdZHUMWDxwdW0s+YmEyREBXOjoDBlJEOlJHPAgDVkJBIDNNCQZSR0pVNT1yAlszOCYxKmdmU0xIKzVLAAZTWzwzJSgBD1NbKTQ4PB55NyE1KTgzHnUtOEc=
X-ICL-Score: 3.33303423332
Authentication-Results: bimi.icloud.com; bimi=skipped reason="insufficient dmarc"
X-ARC-Info: policy=pass; arc=pass; id=mx.microsoft.com 1; r1=1; r2=1
Authentication-Results: arc.icloud.com; arc=pass
Authentication-Results: dmarc.icloud.com; dmarc=pass header.from=elmosca.es
X-DMARC-Policy: v=DMARC1;p=none;rua=mailto:rua@dmarc.brevo.com
X-DMARC-Info: pass=pass; dmarc-policy=none; s=r1; d=r1; pdomain=elmosca.es
Authentication-Results: dkim-verifier.icloud.com; dkim=pass header.d=elmosca.es header.i=@elmosca.es header.b=l8WxkgJf
Received-SPF: pass (spf.icloud.com: domain of avisosit@elmosca.es designates 40.107.130.141 as permitted sender) receiver=spf.icloud.com; client-ip=40.107.130.141; helo=MRWPR03CU001.outbound.protection.outlook.com; envelope-from=avisosit@elmosca.es
Authentication-Results: spf.icloud.com; spf=pass (spf.icloud.com: domain of avisosit@elmosca.es designates 40.107.130.141 as permitted sender) smtp.mailfrom=avisosit@elmosca.es
ARC-Seal: i=1; a=rsa-sha256; s=arcselector10001; d=microsoft.com; cv=none;
 b=Vb43E+okqgaMhjhMLjwUDJ47xl0MaYq8ZU/WfYr2zDziU6VZBC2X7gY2DeclL1SGrrqXb7s7pfGZItOk0IRF8tTVEOraJAk9HBG3JryluNDKpjz7KBwMyw6Tm30qCtMlCOI3LOzD1daiAaGx21K8ei8zzPGUjVRh3obAcgn1xZShBxOFr1kABMSxUqWq2btX2xygaykbYMAGdJGJXMLm7t4hI8WwjGjOOiYfVPo5w2+KYngV58XIgbTcBgSAXn7+wnpj1jn710zkmIqKu3LF5zD3DNPm8AJDZfnoM4uV3fA0goFmQWOtChoGNn4Zv7RxPZpOHAaNSyKeATnfafxbpg==
ARC-Message-Signature: i=1; a=rsa-sha256; c=relaxed/relaxed; d=microsoft.com;
 s=arcselector10001;
 h=From:Date:Subject:Message-ID:Content-Type:MIME-Version:X-MS-Exchange-AntiSpam-MessageData-ChunkCount:X-MS-Exchange-AntiSpam-MessageData-0:X-MS-Exchange-AntiSpam-MessageData-1;
 bh=Pk6UugGDujUfxmbeIjqmkIpkKyGjioNHUwUbvtlneeA=;
 b=NLV+Foxc9OXVvQpsaY9UBEE7yoT47RjcFERjP6MEV1tQ3HNUmQ9cRjT0lPh3iEaeds6F/Hi+Fs2z5nSEpbABTxOHsgoyEXBVWfZK+NrM+0ZtSq0lt4BdEwH/Qyfz1lx2LURsmBWyYW+g0D2y2lph/4Y2krrgffLRgWyS7YCpvN2bTBcXErmKYUCXV88wAFHq6XJO1uPo86edK6y4TD+kfPe8YGiLus2OK6uxfAPay8MRi7zPvIVP81x3RJF0l1idueq4GYvAoaN1yAfOTkKuVRyrfuJtfhVKQpdv8DOZ0sVBkUxgZSzVwTf+JT1H82jp9FbVCHu9o6jVGKd5rmfa2g==
ARC-Authentication-Results: i=1; mx.microsoft.com 1; spf=pass
 smtp.mailfrom=elmosca.es; dmarc=pass action=none header.from=elmosca.es;
 dkim=pass header.d=elmosca.es; arc=none
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed; d=elmosca.es;
 s=selector2;
 h=From:Date:Subject:Message-ID:Content-Type:MIME-Version:X-MS-Exchange-SenderADCheck;
 bh=Pk6UugGDujUfxmbeIjqmkIpkKyGjioNHUwUbvtlneeA=;
 b=l8WxkgJfmP58UI+WcnlYDPx9jYSisd5GPT19V1jBPd4zVi4Hm6/nTI0fHm3GqRPK0h2TkamVFBp5O046TRpWQw9vekZFTpjtdSnwAkRiueEay+lyVP2lXOr2seIv52neN+OpUnOcZtXWs+MpwpVEA8gtKyoSquXRfT0cLMSyDvQMu63Vzew34NtnuNWVxiD/jOfuTuotSd2kSsiCq+d9Sz09WaQVNviQDo456ihZIlFNEGMUs+SNbJVyR12/4Nwcu88793ld7MERFkO05COKv2usGhG3BYsvofhNVkKrSDMEIjC4Lx1QSTspzc3c377NAPyxsPKP6IRWkAFXMCCotw==
Received: from FRWP191MB3001.EURP191.PROD.OUTLOOK.COM (2603:10a6:d10:17c::16)
 by DU0P191MB2945.EURP191.PROD.OUTLOOK.COM (2603:10a6:10:5a7::12) with
 Microsoft SMTP Server (version=TLS1_2,
 cipher=TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384) id 15.20.9564.8; Fri, 30 Jan
 2026 13:30:12 +0000
Received: from FRWP191MB3001.EURP191.PROD.OUTLOOK.COM
 ([fe80::b6ae:afa2:34b1:57b4]) by FRWP191MB3001.EURP191.PROD.OUTLOOK.COM
 ([fe80::b6ae:afa2:34b1:57b4%5]) with mapi id 15.20.9564.006; Fri, 30 Jan 2026
 13:30:11 +0000
From

… [12358 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/49be479df.md] …

company has been hacked and is being used to send spam.
*   **The "Lure":** The subject "Sad announcement 2026" and the text "I should’ve forwarded that image a while ago" are classic social engineering tactics. They use curiosity and emotion to trick you into clicking a link without thinking.
*   **The Link:** As analyzed before, `tahuo.seddwsfe.com:8443` is not a standard website. Using port `8443` is a common way for attackers to host "phishing kits" or "command and control" servers for malware while bypassing some basic web filters.
*   **Mismatched Identity:** The sender's name is "Steve Rehder," but the email address is `avisosit` (which looks like a generic "IT Notice" or "System Notice" account in Spanish).

### What you should do:
1.  **Do NOT click the link.** If you already did, do not interact with the page that opened.
2.  **Delete the email.** Do not reply to it.
3.  **Report it:** If this is a work email, forward it to your IT security team. If it's personal, mark it as "Phishing" or "Spam" in your mail client.
4.  **If you entered information:** If the link took you to a login page (like a fake iCloud or Microsoft login) and you entered your password, **change that password immediately** and ensure Multi-Factor Authentication (MFA) is turned on for that account.

**Summary:** This is a "living off the land" attack where a real company's email system is being used to send malicious links. The "Steve" who sent this is likely a victim of account takeover himself.
