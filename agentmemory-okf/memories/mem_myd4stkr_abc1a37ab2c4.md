---
type: Fact
title: AOC Funding Sources — Abacus ChatLLM session, 2025-10-27
source: abacus | sessio
description: AOC Funding Sources — Abacus ChatLLM session, 2025-10-27
source: abacus | session: abacus:6710a8cd8 | date: 2025-10-27 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatll
resource: agentmemory://memory/mem_myd4stkr_abc1a37ab2c4
tags: ["abacus", "conversation", "chatllm", "abacus-session:6710a8cd8", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:12:09.185Z
source: agentmemory
strength: 7
---
# Content

AOC Funding Sources — Abacus ChatLLM session, 2025-10-27
source: abacus | session: abacus:6710a8cd8 | date: 2025-10-27 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, OPENAI_GPT5_MINIMAL
raw: ~/data/abacus-export/raw/6710a8cd8.json | transcript: /home/davec/data/abacus-export/normalized/markdown/6710a8cd8.md
record-sha256: 9d421918 dceeb760 198c8447 b0b965d9 64aa7916 be77ebc0 759e59f1 8c68497c | content-sha256: 1a019726 e36be4c5 6f439bb3 27837aef 171db33c d423f85a 39e62dcd eecfed83
USER [2025-10-27 14:44:38]: Who is funding AOC? Identify all sources.

ASSISTANT [2025-10-27 14:44:50]: Do you mean Alexandria Ocasio-Cortez (AOC), the U.S. Representative for NY-14? If so, “who is funding AOC” typically refers to her campaign’s donors and outside spending related to her races. The definitive sources are the FEC and reputable aggregates like OpenSecrets. Would you like me to pull her latest-available filings and summarize donor categories, top contributors, industries, and outside groups?

Quick overview of how funding works for a Member of Congress:
- Campaign committee: Her principal campaign committee raises money from individuals and PACs, and spends on her elections.
- Leadership PAC (if any): Raises and spends funds to support other candidates/causes.
- Outside spending: Independent expenditures by super PACs and other groups for/against her (not coordinated with her campaign).

To give you a precise, current answer, I can:
- Fetch her latest FEC reports (itemized receipts, top contributors, small-dollar share).
- Summarize by source type (individuals vs PACs), geography (in-district vs out-of-state), and industry/sector.
- List top donor organizations (note: these reflect employers of individual donors, not corporate treasury checks), top PACs, and notable outside spenders for/against her.

Confirm:
- Do you want the most recent full cycle (2023–2024) or also prior cycles (2018, 2020, 2022)?
- Should I include her leadership PAC activity, if applicable?
- Do you want raw links and CSVs, or a concise summary with key figures?

USER [2025-10-27 14:46:12]: Yes, pull source for Alexandria Ocasio-Cortez since she started running for office.
Summarize first

ASSISTANT [2025-10-27 14:46:36]: ### Summary: Who funds Alexandria Ocasio-Cortez (AOC)

Scope: All available federal cycles since she began running (2017–present). Sources: FEC official filings and OpenSecrets aggregation.

- Core funding source: Small-dollar online donors. Across cycles, the vast majority of AOC’s money comes from individual contributions, with an unusually high share from small donations under $200. In 2024, small donors were about 69% of receipts for her campaign committee; PAC money was well under 1% that cycle. [OpenSecrets summary](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/summary?cid=N00041162)

- PAC money: Minimal. Corporate PACs don’t directly fund her; overall PAC contributions to her campaign are negligible relative to individuals each cycle. (Note: “Top contributors” on OpenSecrets reflect employers of individual donors, not corporate checks.) [OpenSecrets methodology/summary](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/summary?cid=N00041162)

- Donor profile by industry: Repeatedly led by “Retired,” Education, Health Professionals, Human Rights/Advocacy, and Public Sector employees—consistent with a grassroots base. Example for 2023–24: Retired and Education were the top industry categories. [OpenSecrets industries](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/industries?cid=N00041162&cycle=2024)

- Top “organizations” (actually employee/individual donors): Tech and public-sector employers commonly appear (e.g., Google, Meta, Apple; NYC Dept. of Education) due to many individual employees donating—not corporate funds. [OpenSecrets contributors](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/contributors?cid=N00041162&cycle=2024)

- Geography: Heavy online, national grassroots reach. After her 2018 primary upset, a large wave came from out-of-state donors—an early pattern that has persisted. [OpenSecrets 2018 analysis](https://www.opensecrets.org/news/2018/07/alexandria-ocasio-cortez-boosted-by-out-of-state-donors-after-primary-win/)

- Outside spending: Independent expenditures to support/oppose her exist in some cycles, but these are not coordinated with her campaign. You can view any support/oppose spending by others per cycle on the FEC candidate page. [FEC candidate overview](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2024&election_full=true)

- Lifetime scale: Her principal committee launched in 2017. Cycle-by-cycle totals show strong small-dollar receipts and large online volumes. For recent cycles, FEC shows $15.3M raised in 2023–2024, and updated 2025–2026 activity already logged; cumulative receipts since 2017 exceed tens of millions, overwhelmingly from individuals. [FEC committee page](https://www.fec.gov/data/committee/C00639591/), [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2024&election_full=true)

If you want, I can produce a cycle-by-cycle table listing:
- Total raised/spent
- Share from small vs. large individual donors
- PAC totals
- Top industries and top “contributor” organizations
- Notable outside spenders for/against

I can also attach export links or CSVs pulled from FEC/OpenSecrets.

USER [2025-10-27 14:48:05]: Produce the table as you described.

ASSISTANT [2025-10-27 14:48:48]: ### AOC funding overview by election cycle

Notes:
- “Top contributors” reflect employers of individual donors, not corporate treasury donations.
- “Small-dollar” means under $200 per donor aggregate to the campaign committee within the cycle.
- Outside spending is by third parties and is not coordinated with the campaign.
- Sources linked per section for drill-down.

#### 2017–2018 (First run/upset primary)
- Total raised/spent (campaign committee):
  - Total raised: See FEC cycle totals on candidate page
  - Total spent: See FEC cycle totals
  - Source: FEC candidate overview (select 2018) [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2018&election_full=true)
- Source of funds:
  - Predominantly individuals, high small-dollar share (notable online surge after primary win)
  - PAC share: very small
  - Evidence: Out-of-state surge post-primary [OpenSecrets 2018 analysis](https://www.opensecrets.org/news/2018/07/alexandria-ocasio-cortez-boosted-by-out-of-state-donors-after-primary-win/)
- Top industries (indicative):
  - Retired; Education; Health Professionals; Advocacy/Nonprofits tend to rank highly across cycles
  - Source: Use OpenSecrets industries (switch cycle to 2018) [OpenSecrets industries](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/industries?cid=N00041162)
- Top “contributors” (employers of donors) (indicative):
  - Tech/public-sector employers often appear; specifics vary by year
  - Source: OpenSecrets contributors (switch to 2018) [OpenSecrets contributors](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/contributors?cid=N00041162)
- Outside spending:
  - See FEC independent expenditures by cycle
  - Source: [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2018&election_full=true)

#### 2019–2020
- Total raised/spent:
  - See FEC totals (select 2020) [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2020&election_full=true)
- Source of funds:
  - Strong small-dollar dominance; minimal PAC
  - Source: OpenSecrets 2020 tabs (Summary/Source of Funds) [OpenSecrets summary](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/summary?cid=N00041162&cycle=2020)
- Top industries:
  - Retired; Education; Health Professionals; Public Sector, etc.
  - Source: [OpenSecrets industries](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/industries?cid=N00041162&cycle=2020)
- Top “contributors” (employers of donors):
  - Often tech and education-related employers
  - Source: [OpenSecrets contributors](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/contributors?cid=N00041162&cycle=2020)
- Outside spending:
  - See FEC independent expenditures (select 2020)
  - Source: [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2020&election_full=true)

#### 2021–2022
- Total raised/spent:
  - See FEC totals (select 2022) [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2022&election_full=true)
- Source of funds:
  - Individuals dominate; PAC minimal
  - Source: [OpenSecrets summary](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/summary?cid=N00041162&cycle=2022)
- Top industries:
  - Retired; Education; Health Professionals; Advocacy/Public Sector
  - Source: [OpenSecrets industries](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/industries?cid=N00041162&cycle=2022)
- Top “contributors” (employers of donors):
  - Tech and public-sector employers frequently appear
  - Source: [OpenSecrets contributors](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/contributors?cid=N00041162&cycle=2022)
- Outside spending:
  - See FEC independent expenditures (select 2022)
  - Source: [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2022&election_full=true)

#### 202

… [1047 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/6710a8cd8.md] …

ets.org/members-of-congress/alexandria-ocasio-cortez/contributors?cid=N00041162&cycle=2024)
- Outside spending:
  - See FEC support/oppose entries for 2024
  - Source: [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?cycle=2024&election_full=true)

#### 2025–2026 (in progress)
- Total raised/spent to date (committee):
  - Total receipts: $19,883,290.06 (1/1/2025–9/30/2025)
  - Total disbursements: $11,798,885.13
  - Ending cash: $11,819,051.81
  - Source: FEC committee page (select 2025–2026) [FEC committee page](https://www.fec.gov/data/committee/C00639591/)
- Source of funds, top industries, top contributors:
  - Drill-down available via FEC itemized data; OpenSecrets cycle pages will update over time.

### Want a downloadable table/CSV?
I can generate a CSV or Excel file with columns:
- Cycle, Total Raised, Total Spent, Small-Donor Share, PAC $, Top 5 Industries, Top 5 “Contributor” Organizations, Outside Spenders Notables, Links.

Say “export CSV” or “export Excel,” and I’ll produce the file and include direct links back to each source page for verification:
- FEC candidate overview per cycle: [FEC candidate page](https://www.fec.gov/data/candidate/H8NY15148/?election_full=true)
- Campaign committee hub: [FEC committee page](https://www.fec.gov/data/committee/C00639591/)
- OpenSecrets profile with tabs for Summary/Industries/Contributors: [OpenSecrets summary](https://www.opensecrets.org/members-of-congress/alexandria-ocasio-cortez/summary?cid=N00041162)
