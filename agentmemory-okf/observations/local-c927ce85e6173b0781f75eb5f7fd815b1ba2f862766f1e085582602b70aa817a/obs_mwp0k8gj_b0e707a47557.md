---
type: CommandRun
title: Extracted Texas Assumed Name Act (Ch. 71) sections from saved HTML
description: Python regex strip of /tmp/bc71.html to locate penalty and definition text
resource: agentmemory://observation/obs_mwp0k8gj_b0e707a47557
tags: ["Texas Assumed Business or Professional Name Act", "assumed name definition", "Class A misdemeanor", "fraudulent filing offense", "HTML text extraction with Python regex", "deceptively similar name", "commandrun"]
timestamp: 2026-11-20T13:27:23.337722+00:00
source: agentmemory
session_id: local-c927ce85e6173b0781f75eb5f7fd815b1ba2f862766f1e085582602b70aa817a
importance: 4
confidence: 1
---
# Summary

The agent used a Python one-liner to strip HTML from a downloaded copy of Texas Business and Commerce Code Chapter 71 and grep around keywords related to deceptive use of assumed names and criminal penalties. It confirmed the Act's definition of assumed name, the Class A misdemeanor for intentional general violations (Sec. 71.202), the fraudulent filing offense (Sec. 71.203), and the civil bar/award provision around Sec. 71.201. This provides the statutory basis for analyzing naming and filing compliance.

## Facts
- Command ran in /tmp: inline Python reads /tmp/bc71.html, removes script/style and tags, unescapes HTML, normalizes whitespace.
- Searched keywords: 'deceptively', 'same as', 'criminal', 'offense', 'Class A', '71.201', '71.202'; printed first match with 600 chars before and 900 after, truncated to 1500 chars each.
- Source document: Texas Business and Commerce Code, Title 5, Subtitle A, Chapter 71 "Assumed Business or Professional Name" (Assumed Business or Professional Name Act, Sec. 71.001), added by Acts 2007, 80th Leg., R.S., Ch. 885 (H.B. 2278), Sec. 2.01, eff. April 1, 2009.
- Sec. 71.002 defines "assumed name" per entity type (individual, partnership, LP, company, corporation, LLC...) including surnames suggesting additional owners such as "Company," "& Company," "& Son," "& Sons," "& Associates," "Brothers."
- Sec. 71.202 ("Criminal Penalty: General Violation"): offense to conduct business or render a professional service under an assumed name and intentionally violate the chapter; punishment is a Class A misdemeanor.
- Sec. 71.203 ("Criminal Penalty: Fraudulent Filing"): prohibits knowingly or intentionally signing/presenting a filing that falsely indicates signing authority, contains a material false statement, or is forged.
- A related provision (likely Sec. 71.201) bars actions on a contract or act using an assumed name until a certificate is filed, and lets the court award expenses including attorney's fees for locating and serving the defendant.
- Tool output was truncated, so the 'deceptively' and '71.201' match excerpts were not fully visible.

## Concepts
- Texas Assumed Business or Professional Name Act
- assumed name definition
- Class A misdemeanor
- fraudulent filing offense
- HTML text extraction with Python regex
- deceptively similar name

## Files
- `/tmp/bc71.html`

_Importance: 4 · Confidence: 1_
