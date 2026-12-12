# Project notes / decision log

> **⚠️ READ THIS FIRST:** Entries are newest-first. The section
> immediately below this line is the current state of the project.
> Do NOT scroll to the bottom for "the latest" — that's the oldest
> entry, from the very first setup session. A status check done
> against the bottom of this file on 2026-08-19 produced several
> incorrect "still open" items that had actually been resolved days
> earlier — see the "HTTPS confirmed live; correcting a stale status
> check" entry below for what that looked like and why it happened.
> When in doubt, check the date on the entry, not its position.

Running log of setup decisions and open items. Newest entries at top.

## 2026-12-12 — Status check, same-day Fed post, stale-post refreshes, reverse links, four scheduled posts, disclaimer fix

- **Status check first:** repo head was 52d1515 (12-07), no commits since. The 12-08, 12-09 and 12-10 scheduled posts went out via late scheduled Deploy runs (last Deploy 12-11 21:57 UTC, green; Daily post reminder green, open reminder issues #71 and #72 are just the reminders). Nothing had been written for 12-11 or 12-12. Live site not fetchable from the session (proxy 403). 12-11 not back-filled.
- **Same-day post (pubDate 2026-12-12, goes live with the push-triggered deploy):** `fed-raises-rates-to-4-percent-4-25-what-it-means-for-your-credit-card-mortgage-and-savings` (news-trends). Read: Fed press release 12-09 (stored copy dated 12-11: 4.00-4.25%, 12-0, statement language, no guidance on further moves), Stockanalysis on the decision and projections (median 4.1% end-2026, 4.6% end-2027 = two more quarter-point rises, 17 of 18 expect higher; PCE 3.7% / 2.4%; unemployment 4.1% / 4.2%; Oct PCE 3.8%; next meeting 01-27), AP via KBTX (White House pressure, Warsh remarks, credit card and mortgage effects; no market reaction in it), Stockanalysis and OPB on November CPI (3.7% y/y, unchanged from September because no October annual figure; -0.1% m/m; gasoline -8.6%; energy -4.6%; core 2.9% from Stockanalysis only; next CPI 01-13), Stockanalysis on the November jobs report (-6K, 4.0%, labor force -178K, wages 3.0%, revisions -78K). NOT read: the Fed projections document, Warsh's press conference, BLS releases, any market-reaction coverage. Worked example (invented): $5,000 card +0.25 pt = $12.50/yr, $25 for the half point since September, $50 if two more rises; $10,000 savings $25/$50; $300,000 variable balance $750/$1,500.
- **Refreshed (updatedDate 12-12):** `what-the-federal-reserve-does...` (new "What happened on December 9, 2026" section, description and intro updated), `what-fed-rate-decisions-mean-for-you` (link to the new post), `what-inflation-reports-mean-for-your-budget` (November CPI paragraph), `what-a-recession-actually-means...` (new December 12 snapshot bullets above the kept November 13 ones; the closing "next jobs report" line now says December report in early January).
- **Reverse links added** (a sentence before each footer, no updatedDate change): balance transfers from the credit card interest and debt payoff apps posts; savings buckets from sinking fund, emergency fund and order of operations; lost card from ATMs abroad, managing money abroad and prepaid travel cards; robo-advisors from ETFs vs mutual funds, index funds and target-date fund; DCA from the two bitcoin posts and bitcoin vs ethereum vs stablecoins; deposit insurance from money market and high-yield savings.
- **Four scheduled posts (heroes, pins viewed and nothing clipped, X drafts hand-shortened):** 12-13 `how-to-do-a-monthly-money-review-in-30-minutes` (budgeting; CFPB budgeting blog, archived 2019, page modified 2026-06-25; routine and timings are general practice; invented table: spending categories $136 over, savings $150 under), 12-14 `should-you-pay-off-debt-or-invest-a-simple-way-to-decide` (saving; Fidelity guide dated 2026-09-29: priority order, Rule of 6% and its assumptions, 250 simulations at 70% confidence; 21.19%/22.36% card averages carried over from the Fed G.19 text supplied earlier, not re-fetched; invented examples $3,000 at 22% = $660/yr, $60,000 salary 50% match on 6% = $1,800), 12-15 `how-to-rebalance-your-portfolio-when-and-how-often` (investing-basics; Investor.gov article, undated and no longer updated, and Vanguard rebalancing page in a stored copy, undated; invented $20,000 at 76/24: sell $1,200, or add $1,000 to bonds for 72.4/27.6), 12-16 `how-to-get-the-best-exchange-rate-when-sending-money-abroad` (travel-finance; CFPB sending-money page, CFPB 2013 archived blog, World Bank RPW 6.36% global average (page last updated 2025-08-18), MoneyGram's mid-market blog used only for the concept; provider types described generically with no names or prices; invented $1,000 example: $4 fee at 1.07 vs mid-market 1.10 gives 1,065.72, a no-fee 1.065 offer gives 1,065). Pin tweak: the money-review flow label "Check balances" crowded its arrow, now "Balances".
- **Queue:** the four keywords marked published, plus the Fed post added as published and the pending item "what happens to your money when the Fed raises interest rates" marked published because the Fed post covers it. Pending now 43.
- **Disclaimer page:** added ad-network and cookie wording (cookies, device identifiers and IP address, personalized or non-personalized ads, consent before ad cookies where the law requires it for the EEA and UK, ads separate from editorial, opt-out links) plus new Analytics (GoatCounter) and Email updates (Kit) sections. The old text said the site had no newsletters or sign-ups, which was wrong because the Kit signup is live; fixed in the same edit. **Before any ad network goes live, a consent mechanism for EEA/UK visitors has to exist, because the page now says consent will be asked for.** Not yet checked: the About, editorial-policy and privacy mentions elsewhere for consistency.
- **Still open:** Dangote follow-ups (bonus shares, dividend); UPI after 12-31 (NPCI cap deadline); Eurozone Nov final HICP (due 12-17); "AI company IPOs" queue item needs a rewrite around Anthropic's 11-19 listing; emergency-kit "Japan about to ask" wording unverified; recession post's older November 13 bullets are kept below the new December ones; nothing written for 12-17 onward; GoatCounter snapshot is due again around the new year.

## 2026-12-07 — Status check (12-07 post scheduled, deploy not yet run) and GoatCounter snapshot saved (388 visits)

- **Status check:** repo head was 4aa6e16 (12-04), nothing new since. The 12-07 post (`credit-card-balance-transfers-explained-when-they-save-money-and-when-they-dont`, pubDate 2026-12-07) was in the repo but not live as of 06:09 UTC: the last Deploy run was 12-06 14:25 UTC and none of the 03:15/04:15/05:15 crons had fired (GitHub cron delays again). 12-05 and 12-06 posts went out via late runs; Daily post reminder green both days. Live site not fetchable from the session (proxy 403).
- **Analytics:** saved three cropped GoatCounter screenshots and a summary to `content-pipeline/analytics/` (`2026-12-07-traffic-summary.md`). Tab strip, status-bar URL and the GoatCounter site list / account links cropped off before saving (the first screenshot showed the owner's site list at the top); cropped images viewed before commit. The owner thought a snapshot between 11-16 and today existed; none is in the repo, its history or these notes, so it was not saved, and the comparison is against 11-16.
- 388 visits in 114 days (299 on 11-16): 89 more in 21 days, about 4.2/day, a little below the previous pace. Google 56 (28), Bing 20 (15), chatgpt.com 5. UPI apps post 29 (10) and Australian banking apps post 22 (10) lead the posts; Australia 29 (18). Most of the new visits were Chrome on desktop-size screens and Linux nearly doubled (22 to 42), so part of the growth is probably automated. Ad-network conclusion unchanged.
- **Still open:** reverse links to the balance transfers, savings buckets, lost card abroad, robo-advisor, DCA and deposit-insurance posts (see 12-04 entries); recession post refresh for the 12-04 jobs report and inflation post after CPI on 12-10; Fed post after 12-09; UPI after 12-31; nothing written for 12-11 onward; ad-network wording in `/disclaimer` before any application.

## 2026-12-04 (later) — Stale-post audit, four more scheduled posts (12-07 to 12-10)

- **Audit of live posts, with sources read:** (1) `the-dangote-refinery-ipo-explained` was badly stale (still said not trading). Added a "December 4" update section: allotment about 5.33B shares after the 30% extra-share option, about N2.8T (about $2.05B per ThisDay), applications 11.15B shares (about 272% oversubscribed, Nairametrics), investor counts differ by outlet (about 3.6M to 3.7M), full allotment up to 10M shares then scaling down to an average 7.41% for 500M+ applicants, listing 12-01 as DANGREF with 125.46B shares, opened N650 (+23.8%), high about N682.5, close N629 (about +19.8%, from a headline only), the 10% daily limit lifted for the debut; interim dividend about N2.05T / about N16 a share in USD (Sahara Reporters only, labelled single-source). SEC/NGX notices still not readable. (2) `eurozone-inflation-reports-explained` got a November flash section (12-01: 3.7% vs 4.0% in October and 3.9% expected; energy 18.1%, core 2.4%, services 3.1%, food 1.7%; final due 12-17); noted the October core/energy figures in the secondary table (2.6%/21.0%) differ from the post's 2.5%/20.8%, so probably revised. (3) UPI post: Inc42 (12-01, citing Business Standard) says PhonePe + Google Pay 77% in October 2026 (from 85%+ in Oct 2024), NPCI is weighing another extension of the 12-31 cap deadline, no decision, MDR still has no new date. (4) Fed explainer: 12-03 FedWatch about 91.8% for 25bp / 8.2% for 50bp.
- **Checked, nothing new found:** Binance PoR (latest read is The Block 11-02: 10-asset ZK proof; no newer reserve result found), Nvidia/Huang (no new developments found this week). **Not updated yet:** the recession post and inflation post wait for today's jobs report (12-04 08:30 ET) and CPI (12-10); Fed post after 12-09; Dangote follow-ups (bonus share scheme, dividend payment); UPI after 12-31; emergency-kit "Japan about to ask" wording still unverified.
- **Four new scheduled posts (all US-oriented):** 12-07 `credit-card-balance-transfers-explained-when-they-save-money-and-when-they-dont` (credit; sources NerdWallet updated 2025-11-08 for 3-5% fee and 15/18-month examples, Chase explainer; credit-score paragraph labelled general knowledge; worked example $5,000 at 24%, 3% fee: $343.33/month, about $792 still owed on the old card; $200/month case leaves $2,150), 12-08 `savings-buckets-how-to-split-your-money-across-short-and-long-term-goals` (saving; no sources, all invented numbers), 12-09 `what-to-do-when-your-card-is-lost-frozen-or-blocked-abroad` (travel-finance; Visa lost-card and emergency-replacement pages: 197 countries per April 2025 data, 1-3 days physical, digital in minutes, issuer approves, no fees or phone numbers given; CFPB 12 CFR 1005.6: $50 within two business days, $500 after, 60-day statement rule; credit-card liability and prep tips labelled general knowledge), 12-10 `robo-advisors-explained-what-they-do-what-they-cost-and-who-they-suit` (investing-basics; SEC investor bulletin dated 2017-02-23, no fee or performance data; invented $10,000/20-year/6% example: $32,071 no fee, $30,592 at 0.25%, $26,533 at 1%). Gotchas: `flowSteps` is capped at 4 items (build fails otherwise); the pin shows what was set.
- **Queue:** the four keywords marked published; pending now 48. **Reverse links still to add after each goes live:** balance transfers (from how-credit-card-interest, best-debt-payoff-apps), savings buckets (from sinking-fund, how-much-emergency-fund, financial-order-of-operations), lost card (from ATMs-abroad, how-to-manage-money-while-traveling-abroad, prepaid travel cards), robo-advisors (from etfs-vs-mutual-funds, index-funds, target-date-fund), DCA (from crypto posts), deposit insurance (from money-market and high-yield-savings). Nothing written for 12-11 onward.

## 2026-12-04 — Bitcoin crash post live, two scheduled posts, queue refill

- **Status check first:** repo head was eb1951e (11-25 night); the last scheduled post was 11-30 (bonds), nothing written for 12-01 to 12-03, so no post had gone out since then. Deploy and Daily post reminder runs were green through 12-03.
- **New post `why-is-bitcoin-crashing-quantum-fears-fed-hike-bets-and-what-to-do`** (news-trends, **pubDate set to 2026-12-03** so the push-triggered deploy publishes it immediately: the sandbox clock was still 12-03 UTC, which is 12-04 in Addis; it also fills the missing 12-03 slot). Snapshot 12-03 (reports run to about 12:42 p.m. Eastern). Read: Motley Fool x2 (12-03; $54,042 at 12:05 p.m. ET, range $50,923-$59,774, S&P flat, Nasdaq +0.4%, NSA statement 12-02, Prince's comments, CNBC-sourced $51,359 and the $50,926 dip, 59% below the $126,080 record), Crypto Briefing (14% fall to about $52,859, $1-2.4B liquidations, Glassnode 85,000 BTC accumulation), Cryptonomist (Asian hours: $56,500, Adam Back's reply, 10-year above 5%, DXY high, death cross not yet), Bitcoin Foundation news (Fed Dec 8-9, FedWatch 91.8% / 8.2%, target 3.75-4.00%, Nov ETF outflows $6.2B vs a $5.8B headline, liquidations $580M/4h and $810M/24h, Ali Martinez whale claim). NOT read: the NSA/CISA/ONCD statement itself, BabyPips and Crypto Times (fetch failed), fund-flow data. Left out: Trump Media's pledged-bitcoin loan item (tangential, single source). Anthropic disclosure line included (the reports do not say which AI companies made the discoveries). Worked example: -59.6% from record to $50,926 needs +147.6%; $10,000 at the record is about $4,039; about -14.6% from the prior afternoon's $59,644 (derived from Fool's price change). To refresh: the 12-04 jobs report, the 12-09 Fed decision, any published detail on the cryptography finding, ETF flows.
- **Reverse links:** update paragraph and link added to `bitcoin-breaks-its-cycle-low...` (updatedDate 12-04) and a new "Update, December 4" section in `why-tech-stocks-and-crypto-are-falling-together` (updatedDate 12-04). Still to do after the other two go live: link DCA from the crypto/bitcoin posts and deposit insurance from the money-market and high-yield-savings posts.
- **Scheduled:** 12-05 `dollar-cost-averaging-explained-does-investing-a-fixed-amount-regularly-work` (investing-basics, keyword 94; source Vanguard Feb 2023 paper: lump sum beat a 3-month phase-in about 68% of the time, median 1-year gap about 1.8% on $100,000 at 60/40, 65% with cash interest, phasing in beat cash about 69%; Investor.gov page not on the allowlist so the definition is general knowledge; worked examples are invented prices) and 12-06 `how-bank-failures-affect-your-deposits-what-deposit-insurance-covers` (news-trends, keyword 98; source FDIC "Understanding Deposit Insurance", last updated 2024-04-01; the FDIC financial-products page failed to load, so the neobank/pass-through note and the NCUA mention are flagged general knowledge; joint/trust/retirement rules not read, post points to FDIC's EDIE estimator). US only. Heroes, table pins (all three viewed, nothing clipped) and X drafts generated; the BTC X draft was hand-shortened because the script truncated it.
- **Queue:** 28 pending before; marked the two keywords above published and added the BTC post as published; refilled with 24 new topics (after removing 5 that duplicated live posts: zero-based budgeting, build credit from scratch, automating savings, free investing apps, travel debit cards) plus 7 more. Pending now 52. New topics include the quantum warning explainer, how to read a jobs report, what Fed hikes do to savings and loans, crypto scams in a crash, stablecoin depegs, rebalancing, three-fund portfolio, bear markets, retirement accounts (401(k)/IRA/Roth), mortgages, student loans, leftover foreign currency.
- **Still open:** nothing written for 12-07 onward; Chime/AirOps closed (Drew's 12-02 pass); Dangote, UPI, Eurostat and EPRA items from earlier entries unchanged; the "AI company IPOs" queue item needs a rewrite around Anthropic's 11-19 listing before it is written.

## 2026-11-25 (night) — Bitcoin "breaks its cycle low" post scheduled for 11-27

- **New post** `bitcoin-breaks-its-cycle-low-what-it-means-for-your-money` (news-trends, pubDate 2026-11-27). Snapshot as of Nov 25 UTC; latest price ~$58.6K-$58.9K (JournalArta, Cryptonomist, both still moving). Refresh the figures on the day if the price has moved a lot.
- **Read:** U.Today (11-22, $55,081 low, cycle theory + caveats), Crypto Briefing via TradingView (11-20), JournalArta and Cryptonomist (11-25), plus the earlier CoinDesk/Decrypt/KuCoin reads. **Not read:** Fortune price pages, BitcoinWorld (blocked), fund-flow data. Prices and ETF outflow figures differ across sources and are stated as such.
- **Kept out:** price predictions, buy/sell calls. No Anthropic mention, so no disclosure line needed.
- **Schedule shifted again:** Huang return 11-26, Bitcoin 11-27, down payment 11-28, groceries 11-29, bonds 11-30. Nothing written from 12-01.
- **After go-live (11-27):** link to it from `why-tech-stocks-and-crypto-are-falling-together` and the crypto basics posts.

## 2026-11-25 (evening) — Huang return post for 11-26, schedule shifted, stale-post updates

- **Schedule change:** owner asked for a new post on Jensen Huang's return for tomorrow, so batch 5 moved back a day: 11-26 Huang return (news-trends, same-day style), 11-27 down payment, 11-28 groceries, 11-29 bonds (pubDates edited; nothing else about those three changed). Nothing is written for 11-30 onward.
- **New post `jensen-huang-returns-to-nvidia-what-it-means-for-investors`** (pubDate 11-26, snapshot "as of Nov 25 UTC, latest market figures Nov 24"). Read directly: Nvidia's 11-23 press release as filed with the SEC (unanimous reinstatement as CEO, president and director; "poses no national security risk" after input from senior US government officials; Kress back to CFO; independent directors' investigation continues; new National Security and Export Control Committee; chief compliance officer search). Read as secondary text: ABC News 11-23 (Nvidia +31%+, Dow +3.0%, S&P +4.7%, Nasdaq +6.5%, Dell +20%, Micron +15%, CoreWeave +22%), Al Jazeera 11-24 (FT estimate: $1.16T lost, $952B recovered; "unprecedented pressure"; chips fell Tuesday on unconfirmed China tariff reports), Fox News live 11-24 (+31.5% Mon, -5.8% Tue during the session; AG Blanche: no evidence of criminal wrongdoing, "not under investigation at least not that I saw", declined to address an export probe; Wired via Fox: "very serious personal mistakes", 360 reviews), TheWrap 11-23 (Jones said 11-17 they did not intend to bring him back), Admiral Markets trading blog (closes: 11-12 $166.19, 11-17 $155.46, 11-20 $125.53 (-14.01%), 11-23 $165.05; record close $239.24 on 10-06; secondary, only the 11-12 close was cross-checked) and a market wire repost for the 11-17 earnings (revenue about $115.8B vs about $108.7B expected, Q4 guide about $130B +/-3%, no China data-center compute, gross margin guide 71-72%; fell 2.9% on 11-18). NOT read: NBC, CNBC, Bloomberg (headlines link the decision to Trump's push; post says "reported, not established"), Nvidia's own earnings release, any DOJ or SEC primary text, Wired. Deliberately left out: Schumer's quoted export-law allegation, the named individuals and personal-relationship allegations, the therapy detail, and Admiral's unverified "largest one-day gain on record" claim. Anthropic disclosure line included (Anthropic IPO priced $83, began trading 11-19; reports of its first-day price conflict, $97.17 open per Fox vs $111.50 per Al Jazeera, so no open price is quoted). Worked example from the real closes: -24.5% (11-12 to 11-20) then +31.5% nets -0.7%; a 24% fall needs +31.6% to recover.
- **Existing posts updated (updatedDate 2026-11-25):** `jensen-huang-resigns-from-nvidia...` (one update paragraph near the top; the follow-up post link must be added after 11-26 go-live), `why-tech-stocks-and-crypto-are-falling-together` (new "Update, November 25" section: bitcoin broke the June-July low of about $57,700 per CoinDesk, fell to about $55,030-55,298 depending on source (Decrypt/CoinGecko $55,298, KuCoin summary $55,030), lowest since Sept 2024, rebounded to about $61,300 on 11-23, about 51% below the $126,080 record; $1.5B liquidations in 24h (CoinGlass, via CoinDesk), more than $2B over the weekend (Decrypt), ETF outflows $669.2M on 11-20 and $1.79B for the week; analyst opinions labelled opinions; stocks and rate odds; the original Nov 9 snapshot below it is untouched, and its pin still says "About $75K"), `what-the-federal-reserve-does...` (Dec 9 hike odds 96.2% per CME FedWatch via Decrypt, up from 88.6% on 11-20 and 82% on 11-10; Waller floated a half-point rise per CoinDesk, not seen in Fed text; no half-point priced), and `the-binance-hack-explained...` (secondary repost says Binance finished the ZK proof for the 10-31 snapshot on 11-02 at 12:45 UTC; asset list and ratios not given; no result found for the 11-12 snapshot's proof).
- **Checked, no edit needed or possible:** gold post (no prices quoted; CoinDesk says gold fell about 2% toward $3,500 on 11-20, lowest since Sept 2025, worth a line if the post later quotes prices), bitcoin/ethereum/stablecoins, what-is-cryptocurrency, crypto-news and crypto-storage posts (evergreen, no price figures), UPI (no new fee date found), recession and inflation posts (next jobs report 12-04, CPI 12-10, so not stale yet). Could not verify: Dangote IPO (latest page read is 11-04: allotment timeline had SEC clearance targeted 11-17 and trading around 12-08, unconfirmed; the post's wording was not changed), Eurostat's final October HICP (page not on the allowlist), the 11-13 emergency-kit "Japan about to ask" wording, EPRA.
- **Queue note:** the pending "AI company IPOs" item is now out of date. Anthropic listed on 11-19 (reported offer price $83), so that post needs a rewrite around the actual listing and the Anthropic disclosure line before it is written. Pending count unchanged (the Huang post was a same-day add, not a queued keyword; queue entry appended as published).
- **After 11-26 go-live:** add the follow-up link to the Huang return post in the resignation post and in why-tech; update the why-tech pin only if a new pin is wanted.

## 2026-11-25 — Today's post plus a scheduled batch 5 (11-26 to 11-28)

- Owner said yes to "write the next batch" (11-24 evening, repeated 11-25 morning). Nothing was scheduled for 11-25, so the first post goes out today with the push-triggered deploy; the other three are scheduled (go live via the daily deploy on their pubDate). 11-24 post confirmed deployed (Deploy runs green after the 10:09 UTC push). Nothing is written for 11-29 onward; 28 pending queue topics left.
- **11-25 `how-credit-card-interest-works-apr-grace-periods-and-how-to-avoid-paying-it`** (credit, keyword 95). Sources read: CFPB "What is interest?" (daily periodic rate, average daily balance, grace period on new purchases only, extra payments go to the highest-rate balance) and CFPB "Key terms" (last modified 2022-12-28: APR definition, grace period definition, interest compounded daily, 60-days-late rate increase). Fed G.19 average rates (21.19% all accounts, 22.36% assessed interest, Q3 2026, release 2026-11-06) come from the page text the owner supplied on 11-16; the Fed page itself is not on the allowlist, so it was NOT re-fetched today. Worked example (all invented balances, computed in code): $2,000 for 30 days = $35.13 compounded daily ($35.32 with APR/12); $60/month fixed payment = 51 months and about $1,045 interest, $120/month = 20 months and about $390 (APR/12 model); $400 purchase for 25 days with no grace period = $5.85. Reverse links added from `what-hurts-your-credit-score`, `credit-utilization-explained` and `best-debt-payoff-apps-compared` (no `updatedDate` change).
- **11-26 `how-to-save-for-a-house-down-payment-a-step-by-step-plan`** (saving, keyword 97). Sources: CFPB "Determine your down payment" (read: mortgage insurance likely under 20%, closing costs typically 2-5%, assistance programs), NerdWallet "FHA Loans: What to Know in 2026" (updated 2025-12-29: 3.5% at 580+, 10% at 500-579, MIP life of loan under 10% down). Fannie Mae HomeReady (3% down, education for first-timers) and VA/USDA zero-down come from the owner-supplied page text and an earlier NerdWallet fetch, not re-read today; the NAR 2025 "first-time buyers put down about 10%" figure is NerdWallet's report of NAR, not NAR itself. US only. Worked example on a made-up $300,000 home: 3.5% / 10% / 20% down with 2-5% closing costs, totals $16,500-25,500 / $36,000-45,000 / $66,000-75,000, monthly over 60 months $275-425 / $600-750 / $1,100-1,250 (no interest, no assistance).
- **11-27 `how-to-cut-grocery-costs-without-extreme-couponing`** (budgeting, keyword 99). Sources: USDA monthly Cost of Food report for October 2026 (read via fna.usda.gov, page updated 2026-11-13: Thrifty family of four $1,024.60/month, individual plans, household-size factors) and the University of Nebraska-Lincoln extension article (2024: ~20% of consumer food waste tied to date-label confusion, plan around what you have, list with quantities, bulk only for what you finish, ugly produce, fridge 40°F / freezer 0°F). Worked example computed in code: two adults (one female, one male, 20-50) Thrifty $630.63 vs Moderate-Cost $809.49 a month with the 10% two-person factor, a gap of $178.86 a month or $2,146 a year. Unit-price and "don't shop hungry" tips are labelled general practice. Local prices differ from the US figures.
- **11-28 `how-bonds-work-and-why-their-prices-move-with-interest-rates`** (investing-basics, keyword 101). Sources: SEC Investor.gov bulletin on interest rate risk (2013-06-26: opposite-direction rule, the 3% coupon / $1,000 / 10-year example, $1,082 and $925; longer maturity and lower coupon mean more risk; hold to maturity; US government doesn't guarantee market value), FINRA bonds and duration page (2024-09-19: duration 10 means about 10% per 1 point), TreasuryDirect Treasury Bonds terms (from the owner-supplied page text; its 20-year 5.125% and 30-year 6.250% rate rows were deliberately NOT quoted, so no current rates appear). Both Investor.gov prices were reproduced in code ($1,081.99 and $925.04). Worked example (invented $1,000 5% coupon bonds, semi-annual, rates 4% / 6%): 2-year $1,019 / $981, 10-year $1,082 / $926, 30-year $1,174 / $862 (computed in code). Credit, inflation, reinvestment, liquidity and currency risk are labelled general knowledge. No picks, no predictions, no current yields.
- Per post: hero, `table` pin (all four viewed in one sheet, titles fit, nothing clipped), X draft hand-shortened (the script's credit-card one truncated mid-sentence), queue entries marked published (4 one-line diffs). Build clean (108 pages; 3 scheduled not yet live; 6 images pruned from dist). Tracked Pinterest feeds regenerated on the real date 11-25, which also caught them up on posts live since 11-17; no scheduled post is in them, so they were committed as is. Rerun `npm run pinterest:feed` on 11-26, 11-27 and 11-28 only if a later commit touches feeds.
- **To do after each go-live:** reverse links from live posts to the new ones: down payment (from `how-much-emergency-fund`, `high-yield-savings-accounts-explained`, `financial-order-of-operations`), groceries (from `envelope-budgeting-method`, `what-inflation-reports-mean-for-your-budget`, `how-to-save-money-on-a-low-income`), bonds (from `etfs-vs-mutual-funds`, `what-a-target-date-fund-actually-does`, `index-funds-explained-for-beginners`, the Fed explainer). Re-verify the Fed G.19 figure when the next quarterly release lands and the USDA figures monthly. Next pending queue keywords: 94 dollar-cost averaging, 96 expense-splitting apps, 98 bank failures and deposit insurance (state limits only from the regulator's own page), 100 balance transfers.

## 2026-11-24 — Status check, manual deploy for today's post, Drew's follow-up and our reply

- **Status check (09:17 UTC):** repo head was `0936adb` (the 11-18 NOTES entry); nothing new since. Today's scheduled post (`how-rotating-savings-groups-work-ekub-chama-susu-and-what-to-watch-out-for`, pubDate 2026-11-24) was in the repo but not live: the last Deploy to GitHub Pages run was 11-23 15:58 UTC (it builds with that day's date, so it can't include a 11-24 post) and none of the 03:15, 04:15 or 05:15 UTC crons had fired. Same pattern as 11-04, 11-14 and 11-17. The Daily post reminder ran fine (01:33 UTC). Nothing is written or scheduled for 11-25 onward.
- **Manual deploy:** pushing this NOTES commit to main triggers the deploy workflow (it also runs on push), which rebuilds with today's date and publishes the 11-24 post. Outcome to be checked after the push.
- **Chime / AirOps (Drew Sullivan):** follow-up arrived 11-23 (21:34 local): they have until Wed 11-25 to finalize the placement and ask again for our fee, payment terms and live duration. Still no budget, no named Chime contact and no confirmed agency name from them; the emails come from `chime-editorial.com`, which is not Chime's own domain, and the first ones were mass-style ("Hi there", "Hi Contact"). Unsubscribe links not clicked.
- **Our reply (sent 11-24, about 13:06 local, owner's own edited version of the "ask their budget first" draft):** no commitment to the 25 Nov deadline; written terms and an editorial-policy update must come first; asks for their budget range (one-off or campaign), written confirmation from Chime that AirOps is authorized, preferred format, and payment terms; says we prefer a stablecoin or a USD bank wire, paid in full before publication; asks for everything in the email body, no attachments or links; repeats our rules (we write or approve copy, claims checked against Chime's own pages, balanced comparisons and risk notes, `rel="sponsored"` on every link). Not repeated this time: our standalone-post-only position, a named Chime contact, the live duration. Restate them in the next reply if they push for an insertion into an existing guide. Nothing agreed.
- **Reference points discussed (no site changes):** BuzzStream 2026 data: average guest post about $295 direct from the site and $461 through vendors; link insertions average $179 ($113 at DR 0-9, $144 at DR 10-19). Neither is finance-specific. This site is about three months old with roughly 5 organic visits a day, so expect the low end; a flat-fee draft opened at USD 350 as an anchor, with a likely landing of about $150-300. Effort for a standalone sponsored post: a few hours (writing, fact-checking every Chime claim against its own pages, policy-page update, sponsored label and tagged link, up to two rounds of factual edits).
- **Safeguards agreed:** verify identity through Chime's own contact page rather than details in the emails; nothing is published until payment has cleared; refuse overpayment or refund requests; no attachments or links from them and no downloaded "suggested copy"; the link goes only to a chime.com address we type or verify ourselves, any URL change needs our approval, and we recheck it periodically; keep the "Sponsored" label, `rel="sponsored"` and the risk notes whatever they ask; invoice carries the payee name matching the receiving account; keep all emails and the written terms. Payment details appear only on our invoice and are never changed by email.
- **Still open:** wait for their reply; independent check with Chime that AirOps is authorized; update the editorial-policy and About pages before any paid piece goes live (they currently say we take no payment for coverage); then a standalone post labelled "Sponsored" with its own disclosure. Also open: write the next batch of evergreen posts for 11-25 onward (not yet asked) and the refresh list from 11-13 (Dangote after SEC allotment, Binance ZK proof, Nvidia after 11-17 earnings, EPRA, UPI, final Eurozone October figures).

## 2026-11-18 — Chime agency reply and Pocket Clear confirmation

- **Pocket Clear:** developer Aravind Srinivas replied 11-16 (09:27 local) to the follow-up email: he read the iPhone-tracker note in the UPI apps post and says it is accurate, nothing to correct. No change to the post; no inclusion promise, free Pro offer still declined.
- **Chime:** Drew Sullivan replied 11-17 (16:13) and now signs as AirOps, "coordinating this campaign on behalf of Chime" (earlier emails came from chime-editorial.com; agency name and a named Chime contact still to be confirmed). They want a clearly labeled sponsored mention inside the existing "Best Ways to Automate Your Savings" guide (recurring transfers and round-ups section), agree to separation from editorial rankings, rel="sponsored", balanced comparisons or risk notes, claim verification, and owner writing or approving copy; no suggested copy yet. They did NOT give a budget, fee, schedule or duration; they asked for ours.
- **Owner's position:** separate, standalone post labeled "Sponsored", not an insertion into an existing guide (conflicts with the current editorial-policy/About wording that says no payment for coverage; those pages must change before any paid piece goes live). Reply drafted 11-18 (not confirmed sent): asks for their budget range first, agency/contact confirmation, and written terms (no Chime approval beyond fact-checking, right to decline unverifiable claims, agreed live period, payment terms and schedule). Nothing agreed.

## 2026-11-13 (later) — Stale-post refresh: recession, inflation, Fed explainer, Eurozone, why-tech, volatility

- Owner asked which earlier posts needed checking, then to do the four most stale plus the Nvidia reverse links. All edited posts got `updatedDate: 2026-11-13` (volatility post: one added link only, no date change).
- **Recession** (`what-a-recession-actually-means-for-your-personal-finances`): the "hiring looks weak" bullet was wrong after the 11-06 jobs report. Now: October +165,000 (vs about 59,000 expected in one wire report, other outlets differ), unemployment 4.1% (from 4.2%), Aug revised to 186,000 and Sept to 60,000, U-6 7.9% (from 7.6%), average hourly earnings +3.1% y/y; added a prices bullet (CPI 3.7% y/y to Sept, +0.4% in Oct vs 0.3% expected; Fed held 3.75-4% on 10-28 with two hike dissents) and a markets bullet linking why-tech. Source: wire story via WBTV (11-06) and ABC (11-10); BLS release itself not read. Next: November jobs report early December (date not verified).
- **Inflation** (`what-inflation-reports-mean-for-your-budget`): replaced the July 3.4% headline with 3.7% (12 months to Sept, per ABC) plus the Oct monthly figures (+0.4% headline, core +0.3%, shelter +0.3%, per Stockanalysis). ABC reports NO October y/y rate exists because BLS didn't collect October 2025 prices during the shutdown. The worked example's rent change was raised from 6% to 8% so the personal rate (now 4.9%, was 3.9%) still sits clearly above the 3.7% headline; arithmetic run in code. I do not have a US core y/y figure for Sept, so the old "core 2.5%" line was dropped. Next CPI: 12-10 (Stockanalysis).
- **Fed explainer** (`what-the-federal-reserve-does...`): added an October 28 section (held 3.75-4%, 10-2, Cook and Hammack dissented for a quarter-point hike, statement language from federalreserve.gov), fixed the "next meetings are October 27-28 and December 8-9" line, added CME FedWatch about 82% for a December hike (ABC 11-10, labelled as market pricing), and a hedged note that one report says the Fed will cut its number of meetings from 2027 (Nation Thailand; unverified, the Fed page didn't say). The short 08-19 Fed post is evergreen and unchanged.
- **Eurozone** (`eurozone-inflation-reports-explained-reading-the-hicp`): added an "Update, November 13" section: October flash HICP 4.0% (highest in over three years), energy 20.8%, non-energy industrial goods 1.2%, core 2.5% unchanged; services and food not found. Source: GMK Center 11-05, not Eurostat directly. The September table, worked example and the pin (3.8%, 18.9%, 2.5%) are deliberately unchanged because they are the latest FULL breakdown. Final October figures due 11-18; November flash timing is stated generally only.
- **Why-tech** (`why-tech-stocks-and-crypto-are-falling-together`): added an "Update, November 13" section (Nvidia resignation and 11-12 close per CNN, Oct CPI, rate-hike odds 82% vs 73-77% earlier, bitcoin not refreshed), replaced the stale "intelligence reports unconfirmed" and "CPI due Tuesday" wording, and linked the Nvidia post twice. The Nvidia post now has reverse links from why-tech and the volatility post.
- **Not done, still due:** Dangote (after SEC allotment, target 11-17; listing reported around 12-08, unconfirmed), Binance (the ZK proof for 10 assets reported 11-02 by The Block and others; read only The Block, so the Binance post still says it can't tell what happened to the 11-03 proof), EPRA refresh after the 11-14 announcement (gas post), emergency kit post's "Japan is about to ask" wording (Japan's request was planned for 11-02; not yet confirmed from a source I read), UPI recheck (Diwali was 11-08; no new fee date found), Nvidia post after 11-17 earnings, final Eurozone Oct figures 11-18.

## 2026-11-13 — Jensen Huang / Nvidia same-day post, travel cards post moved to 11-16

- Owner asked (01:50 local, 11-13) for a post on Jensen Huang and the current situation if today's article wasn't live yet. Published as scheduled post `jensen-huang-resigns-from-nvidia-what-it-means-for-investors` (news-trends, pubDate 2026-11-13, goes live with the 03:15 UTC deploy). It took the 11-13 slot; `prepaid-travel-cards-vs-travel-debit-cards-which-to-carry-abroad` moved from 11-13 to 2026-11-16 (no other post links to it, footer has no specific date). Nothing is written for 11-14 onward beyond the high-inflation (11-14) and subscriptions (11-15) posts. Hero, `table` pin (viewed clean), shortened X draft, queue entry added as published (not one of the pending keywords), reverse links NOT yet added.
- Snapshot as of the evening of 11-12 UTC. Confirmed (Nvidia release 11-12, SEC filing, board statement 11-08, Huang's letter): Huang resigned as CEO, president and director, no reason given; CFO Colette Kress interim CEO and stays CFO; Harvey C. Jones first chair; earnings still Tue 11-17; board opened an independent investigation 11-08 (not mentioned in the resignation release); Huang acknowledged an affair in a letter to staff 11-08 without naming anyone. Reported/unconfirmed, attributed in the post: NYT on a close relationship with a Megaspeed executive and officials' intelligence claims, The Information's $7.5B chip-purchase network, WSJ on the board preparing an ouster, Bloomberg on the lawyer's intervention, and a further personal allegation about a colleague that the post deliberately does not repeat. Deliberately NOT named in the post: the Megaspeed executive and the colleague (unproven allegations about named individuals); not repeated: the second/third personal allegations. The FBI line rests on one Yahoo live-blog item (Trump said so), flagged as unconfirmed.
- Stock: -9% 11-05 (Fox, via the why-tech post), >5% down 11-09, about -8% after hours 11-11, down as much as 13% at the 11-12 open, closed down a little over 4% (CNBC headline only; article not fetchable). Yahoo: market value below $4T, third behind Apple and Microsoft. Analyst views attributed as opinions (Bernstein, Oppenheimer, Ives, Stifel). No predictions or picks. Worked example (invented): $800 in a $10,000 fund; 13% = $104, 4% = $32.
- Sources: Nvidia press releases (CEO transition 11-12, board statement 11-08), TechCrunch timeline 11-12, Yahoo Finance live blog 11-12, CNBC headline. NOT readable: CNN live page (robots), CNBC articles, Quartz. The NYT/WSJ/Information/Bloomberg/FT items are second-hand via TechCrunch and Yahoo.
- **Update (same night, after owner screenshots):** read directly from Nvidia's newsroom: Huang's 11-08 message to staff (apology, "unfaithful to his wife", names no one, supports the investigation), the 11-10 statement (independent directors hired ex-acting SDNY US Attorney Joon H. Kim and Wachtell Lipton), and the 11-12 transition release (Huang not quoted). Price from the owner's TradingView chart (11-12 daily, UTC-5): prior close 173.73, open 151.01 (-13.1%), low 148.80 (-14.3%), high of day 167.14, close 166.19 (-4.34%), after hours ~167; chart high 243.37 in early October (close is about 32% below). CNBC live blog: closed down 4.3%, new 52-week low early, on track to close below $4T for the first time since July 2025 but finished just above; Alibaba about -7% in Hong Kong on unconfirmed reports it was a Megaspeed customer; a CNBC headline/video says Huang agreed to testify before Congress before Thanksgiving (11-26; headline only, details unread). Replaced the Yahoo "fell below $4T, third place" line. The owner's SEC search screenshot did not show the 8-K, so the 11-11 acceptance date is still TechCrunch's. CNBC's page timestamp read "Fri Nov 13 5:38 PM EST", which can't be right on 11-12 UTC; not cited. Still open: the testimony details, the FBI line, CNN.
- **Update 2 (same night, more owner screenshots and the 8-K text):** the SEC 8-K (item 5.02, event date 11-11, signed 11-12 by Kress) was read directly: board accepted the resignation 11-11, Kress (59) interim CEO and stays CFO, Jones (73, on the board since 1993) chair; no reason given. Read via screenshots: NYT 11-10 "The Woman in the Middle of Nvidia's Spy Scandal" (Megaspeed bought billions of Nvidia chips 2024-2026, cloud partner 2023, Commerce check of a data center late 2024 with equipment still boxed, Singapore still investigating Megaspeed, Alibaba dominant customer per a person familiar, NYT says US officials concluded the executive was a Chinese intelligence asset, China denies); WSJ 11-12 (opening paragraphs, headline refers to two affairs, NVDA -4.34%); BBC (Trump said he spoke to Huang Monday, that Huang said he had no idea she was a spy, and that he knows the FBI is looking into it, no details; FBI declined to comment; Beijing called the claims groundless; proposed California shareholder class action vs Nvidia and Huang; BBC says Nov 9 fall was more than 4% and about $250bn, AP says more than 5%; congressional briefing request, unclear if he'd appear). The FBI row now rests on BBC reporting of Trump's statement, not an FBI confirmation. Added an export-control section and a lawsuit row. Deliberately still excluded: the executive's name, her husband and business partner, her business history and fines, photos, the second relationship's detail. Still open: testimony details (headline only), CNN, Bloomberg/Information/FT at source.
- **Update 3 (03:00 local, CNN live text, BBC live page, Bloomberg opening):** CNN live blog (read as text): close -4.34% (about $182B erased), low -14.35% (about $600B), Nasdaq -0.39%, S&P -0.35%, AMD +5.86%, Broadcom +5.54%, CoreWeave -6.86%, down 30.5% from the 10-06 record (about $1.76T), Vanda record retail net buying $111M first 30 min. AG Todd Blanche (11-12): DOJ with Commerce is investigating whether a Singaporean company bought Nvidia chips to send to China; DOJ has NOT determined whether the executive was a Chinese agent, which qualifies the NYT's "US officials concluded" line (now in the table). Testimony: CNN says House GOP leaders are in talks for a closed-door briefing as soon as next week; BBC (citing CBS) says he's willing; Bloomberg headline says he agreed; CNBC says before Thanksgiving. Not settled. WSJ and Bloomberg call it an ouster; Nvidia says resignation (added to the post). Replaced the 32% chart-high figure with CNN's 30.5% from the record. Left out: Blumenthal's donation allegation, Tillis/Thune/Lutnick politics beyond the one neutral line, BBC's naming of the colleague. Bloomberg nav item "Nvidia's $10 billion Anthropic IPO pledge in focus with CEO exit" is a possible same-day follow-up; if written it needs the Anthropic disclosure line (see the AI company IPO queue item).
- To refresh: after the 11-17 earnings (Kress's first call, guidance); when a permanent CEO is named; whether the board investigation reports; any DOJ/Commerce/congressional action; whether the FBI claim is ever confirmed. Also add reverse links after go-live from `why-tech-stocks-and-crypto-are-falling-together` (its "what Nvidia's investigation will find" unknown, about line 79) and `what-stock-market-volatility-means-for-your-savings`, and update that post's "intelligence reports are unconfirmed" wording to point to the new post.

## 2026-11-12 — Binance hack post updated with Binance's completion email and X post

- Owner supplied three screenshots (Binance's email to users and its X post, 11-12) and asked to use them as the update. Added an "Update, November 12" section near the top of `the-binance-hack-explained-what-happened-and-what-it-means-for-you` and set `updatedDate: 2026-11-12`. The original 11-01 snapshot text is kept, with the intro, coverage table (new "Complete" row), proof-of-reserves point, unknowns, mistakes, getting-started step 5, description and footer adjusted.
- What Binance says (own statements, read from screenshots only): coverage of affected assets complete; more than $6.34B of company funds committed, tokens bought via market and OTC channels, funded by partial SAFU deployment, part of the Futures insurance fund above its required level, and corporate treasury; SAFU to be replenished to about $1B; new PoR snapshot 2026-11-12 00:00 UTC covering 198 tokens; full zero-knowledge proof takes about 40-50 hours (so roughly 11-13 to 11-14 UTC); withdrawals still reopening in phases, no dates; a very small number of delisted tokens affected, holders covered via the delisting process; standard anti-scam warning.
- Not answered by those sources and left explicit in the post: how the attacker got in, how much is frozen or recovered, what happened to the ZK proof Binance said was due 11-03, the full incident report. The post says it can't tell from these sources what happened to the 11-03 proof.
- To refresh: when the ZK proof is published (about 11-13/14 UTC), when later withdrawal phases are confirmed, and when the full incident report lands. No pin or X draft change needed (pin table unchanged).

## 2026-11-16 — GoatCounter cumulative snapshot saved (299 visits); Chime link-building outreach

- Saved three cropped GoatCounter screenshots and a summary to `content-pipeline/analytics/` (`2026-11-16-traffic-summary.md`). Tab strip, address bar and the GoatCounter site list (it shows the owner's other sites, and this site is deliberately unbranded) cropped off before saving, since the repo is public.
- 299 visits in 92 days, up from 267 on 11-09 (about 5.3/day since). Google 28 (21), Bing 15 (flat), chatgpt.com 5, Pinterest 1. Australia 18 (11) with the Australian banking apps post now in the top ten. Outlier day (label now 64, earlier notes said 56) still in the data. Ad-network conclusion unchanged: real organic traffic about 4-5/day, too small for meaningful revenue.
- Inbound: a link-building agency (sender `chime-editorial.com`, says it acts for Chime) emailed the contact inbox three times (11-02, 11-10, 11-13) asking to add Chime to `best-ways-to-automate-your-savings`, later offering a "paid placement or link exchange". Not verified as genuinely Chime. Current published policy (editorial-policy page, About page) says we don't take payment for favorable coverage or rankings and that any change is disclosed on that page. Owner asked for a reply requesting rates and terms; nothing is agreed or published. Any paid piece would need a separate, clearly labelled sponsored post with `rel="sponsored"`, and the editorial-policy and About wording would need updating first. No link exchange.
- **Reply sent 2026-11-16, 01:13 local (22:13 UTC 11-15)** from the contact inbox to the agency sender. Text, in short: thanks, sorry for the delay; independent editorial site, no payment for favorable coverage or rankings, sponsored placements only if clearly labelled, kept separate from editorial content, with `rel="sponsored"` on all links; no link exchanges. Asks for: (1) who they represent: agency name plus a Chime contact or written confirmation they're authorised; (2) what they have in mind: standalone sponsored post or a mention in an existing guide, and which; (3) compensation: amount, terms, schedule; (4) how long the placement must stay live; (5) editorial control: we write or approve all content, no unverifiable claims on returns/approvals/features, we can include balanced comparisons and risk notes. Asks them not to send suggested copy yet; terms must be confirmed in writing before we decide. No commitment made.
- Waiting on their reply. Red flags to judge it by: no named Chime contact, token fee, pressure for a followed (non-sponsored) link, or insisting on supplying the copy. Do not click the unsubscribe link in their emails. If a deal looks real: update the editorial-policy and About wording first, add a disclosure on the sponsored page itself, and keep it out of the existing guides.

## 2026-11-16 (sources supplied by owner) — Gas post refreshed; source pages saved for the next batch

- Owner pasted the text of pages I can't fetch (Fed G.19, Fannie Mae HomeReady, USDA food plans, a Kenyans.co.ke EPRA report, CFPB APR and grace-period pages, TreasuryDirect Treasury Bonds, time.et fuel prices). Used now: `is-the-cheaper-gas-station-worth-the-detour` (Kenya and Ethiopia rows, `updatedDate: 2026-11-16`, footer). Kenya: EPRA kept prices unchanged for 15 Nov to 14 Dec 2026 (super petrol KSh 226.96 Nairobi, diesel 227.76, kerosene 219.87, 8% VAT; KSh 4.6B from the Petroleum Development Levy Fund averted rises of KSh 8.58 petrol / 10.54 diesel / 1.16 kerosene). Source is the Kenyans.co.ke article of 11-14, not EPRA's own release; the old Mombasa figure was dropped. Ethiopia: time.et (third-party tracker, says last checked July 2026) lists petrol 167.5 and diesel 163 ETB/litre from June 2026, up from 132.18 and 139.84 in March 2026; flagged as possibly stale, Ministry of Trade announcement still unread. Nothing built or deployed beyond the markdown change.
- **Saved for the next batch (all as supplied by the owner on 11-16):**
  - Credit card interest: Fed G.19 released 2026-11-06 (Q3 2026): credit card plans all accounts 21.19%, accounts assessed interest 22.36% (Q2 2026: 20.94% and 22.15%; Q1: 21.00% and 21.52%); footnote says "all accounts" is the stated APR averaged across accounts and "assessed interest" is finance charges over average daily balances. CFPB APR page (last reviewed 2023-08-28): interest rate is the price of borrowing, usually stated as a yearly APR; pay in full by the due date to avoid purchase interest. CFPB grace period page (reviewed 2024-09-23): grace period is the time between cycle end and due date; issuers aren't required to offer one but most do on purchases; if you lose it you pay interest on the unpaid balance and on new purchases from the purchase date; bills must be mailed at least 21 days before due; cash advances generally accrue interest from the transaction date; paying in full only some months can lose the grace period for that month and the next. Earlier CFPB fetch: issuers usually compute interest daily on the average daily balance (daily periodic rate); payments above the minimum go to the highest-APR balance first.
  - House down payment: Fannie Mae HomeReady: as low as 3% down, no minimum personal contribution, gifts/grants/Community Seconds allowed, cancellable mortgage insurance, first-time buyers must complete homeownership education (HomeView), $2,500 borrower credit for very low-income first-time buyers on loans purchased 2025-03-01 to 2027-02-28; page compares FHA at 3.5%. Earlier NerdWallet (July 2026): conventional 3%, FHA 3.5% at 580+ and 10% at 500-579, VA/USDA 0%, closing costs 2-6%, NAR 2025 first-time buyers put down 10%.
  - Groceries: USDA monthly cost of food, October 2026 (page updated 2026-11-13). Thrifty Plan reference family of four $1,024.60 a month ($236.50 a week); Thrifty single adults, female 20-50 $254.20, male 20-50 $319.10 (monthly). Low-Cost / Moderate / Liberal monthly, female 20-50: $277.00 / $337.00 / $430.20; male 20-50: $318.50 / $398.90 / $486.80. Costs are for individuals in 4-person households; household-size adjustments: 1-person +20%, 2 +10%, 3 +5%, 4 none, 5-6 -5%, 7+ -10%; all meals prepared at home; costs are updated monthly with CPI. These supersede the May 2026 figures I fetched earlier.
  - Bonds: TreasuryDirect Treasury Bonds: 20 or 30 years, fixed rate set at auction, interest every six months, minimum $100, federal tax but no state or local tax. Latest rates shown: 20-year 5.125% issued 2026-10-23, price per $100 95.853363; 30-year 6.250% issued 2000-08-15, price per $100 107.86 (a usable example of price versus coupon). Earlier: SEC Investor.gov 2013 bulletin and FINRA 2024 duration article.
  - Lost card abroad: CFPB and Reg E pages still unfetched except an older Reg E comment (effective 2020-07-21 to 2023-04-19, so re-verify).
- Still unfetched and wanted: Ethiopia Ministry of Trade fuel announcement, EPRA's own release, Dangote SEC/NGX notice, Binance proof-of-reserves, NPCI circular, Eurostat October HICP, Revolut/PayPal fee pages.

## 2026-11-16 (batch 4) — Evergreen posts scheduled for 11-17 to 11-24

- Owner asked for a batch of evergreen posts until the 24th. **Provenance note:** seven of the eight posts below were already sitting untracked in the working folder when I started (file times 02:50-02:52 local, after the previous wrap-up commit; no images, queue marks or X drafts). I did not write them in this conversation and could not trace them, so I read their frontmatter, link targets and source footers, spot-checked two sources (CPF 4% floor release of 22 Sept 2026 and the World Gold Council Q3 2026 release of 3 Nov 2026 both exist) and adopted them. I did NOT read every body line by line, so a refresh/read-through is still worth doing. Written by me this session: only the 11-24 post.
- Schedule (pubDate): 11-17 `travel-insurance-explained-whats-covered-what-isnt-and-when-you-need-it` (travel-finance), 11-18 `prepaid-vs-debit-vs-credit-cards-key-differences-and-when-to-use-each` (credit), 11-19 `how-gold-prices-work-and-the-main-ways-to-own-gold` (investing-basics), 11-20 `international-money-transfer-services-compared-how-to-choose` (app-comparisons), 11-21 `what-a-target-date-fund-actually-does` (investing-basics), 11-22 `how-to-compare-crypto-exchanges-fees-security-and-regulation` (app-comparisons), 11-23 `singapores-cpf-explained-how-the-central-provident-fund-works` (investing-basics), 11-24 `how-rotating-savings-groups-work-ekub-chama-susu-and-what-to-watch-out-for` (saving). Nothing is written for 11-25 onward.
- The 11-24 post (mine): ekub/chama/susu/ROSCA explainer, saving pillar. Sources: a World Bank chapter "Issues in informal finance" (no author/year on the copy read; group size 6-40, leader, interest-free loan, no legal sanctions) and Kedir, Disney and Dasgupta, Nottingham CREDIT paper 11/05 (Ethiopian equbs, about 24 members, about 2-year cycle, random draw, depletion risk, payout-timing risk; survey data about 2000). No legal specifics for any country; the inflation point is labelled as our reasoning; worked example invented (10 members, 1,000 each; one member stops after month 3, so the seven later turns lose 1,000 each). Cross-links: irregular-income budget, mobile-money-in-Africa, emergency fund, automate-savings.
- Per post: hero, `table` pin (travel insurance, rotating-groups and prepaid pins viewed; all titles fit within 5 lines), X draft hand-shortened, queue entries marked published (8 changed, one-line diffs). Link check run in code: every new post links only to posts that exist and are dated on or before it. Build clean (99 pages, 8 scheduled not yet live, 16 images pruned from dist); tracked Pinterest feeds reverted after the build, as before.
- To do after each go-live: reverse links from live posts to these (e.g. travel-credit-cards and prepaid-travel-cards to travel insurance; the debit/credit and prepaid-cards posts to the 11-18 post; money-transfer and mobile-money posts to 11-20; EPF/PPF, superannuation and NISA posts to CPF; etfs-vs-mutual-funds and index-funds to target-date; crypto posts to the exchanges post; commodities post to gold; emergency-fund and low-income saving posts to the rotating groups post). Regenerate Pinterest feeds on the real dates before committing.
- Queue count now: 92 published, 32 pending (124 entries). Researched but not yet written for a possible next batch: credit card interest and grace periods (CFPB: interest usually from average daily balance; grace period only on new purchases if no balance carried; excess over minimum goes to the highest-APR balance), dollar-cost averaging (Vanguard: invest a lump sum immediately; DCA may suit anxious or near-retirement investors; paper Finlay and Zorn 2023), lost or frozen card abroad (Visa Global Customer Assistance Services, replacement in 197 countries, digital in minutes; US Reg E limits $50 / $500 / unlimited after 60 days, extended for travel, comment version dated 2020), how bonds work (SEC Investor.gov 2013 bulletin: price falls as rates rise, longer maturity more risk; FINRA 2024: duration, 1-point rise cuts price about duration%), house down payment (NerdWallet July 2026: 3% conventional, 3.5% FHA at 580+, 10% at 500-579, 0% VA/USDA, closing costs 2-6%, NAR 2025 first-time buyers 10%), grocery costs (USDA May 2026: single adult Low-Cost $295.40, Moderate $366.30, Liberal $456.25 a month; Thrifty not in that file).

## 2026-11-16 (night) — Session wrap-up: outreach decisions, ad-network plan, Intel suit, queue count

- **Chime agency:** reply sent 01:13 local (see the 2026-11-16 entry above). Waiting on their answer. Owner was open to a paid placement as a revenue test, on our terms only (labelled, `rel="sponsored"`, separate post, no link exchange, written terms first).
- **Pocket Clear developer:** iPhone note added (entry below). Owner has already sent a first reply; a short follow-up saying the note is live (corrections welcome, no screenshots needed, free Pro declined) was drafted and was being finalised when this was written; not confirmed sent. Deploy for the note (59a6894) was green.
- **Ad-network outreach plan (not started):** no pitching; apply as a publisher with `contact@moneymattersdaily.money` and the site URL, verify via snippet or `ads.txt`, then ask support for an account manager and ask for banner/native formats only (no pop-unders, push or redirects on a finance site). Apply to one network first. Before going live add ad-network/cookie wording to the privacy section of `/disclaimer` and check EU consent (France, Italy, Romania, Czechia visitors). Expect near-zero earnings at about 4-5 real visits a day; the value is the approval process, fill rate and look of the ads. Media.net still waits for more volume.
- **Intel shareholder suit (discussed, not written):** Reuters 11-15 reports a proposed class action by the City of Southfield Fire and Police Retirement System in federal court in San Jose, likely filed Fri 11-13, against Intel, CEO Lip-Bu Tan and CFO David Zinsner; class period 07-23 to 10-29; alleges slow disclosure of the PC-sales slowdown and inventory glut and points to Intel's $23B stock sale at $95 in mid-August; shares fell 28.6% on 10-30 (about $140B), closed $59.66 on 11-13. Judged a weak same-day hook. Options if wanted: a short update in `why-tech-stocks-and-crypto-are-falling-together` or the volatility post, or an evergreen "what a shareholder class action means for ordinary investors" post (news-trends). An earlier Intel suit over the 2024 plunge was reported dismissed in 2025 (headline only, details unread).
- **Analytics:** 11-16 snapshot saved earlier (299 visits; commit 11dc299).
- **Queue count at this point:** 124 keyword entries, 84 published, 40 pending (investing-basics 11, news-trends 6, app-comparisons 6, travel-finance 6, credit 5, saving 3, budgeting 3). Scheduled and written ahead: only the prepaid travel cards post (pubDate 11-16). Nothing is written for 11-17 onward, so 11-17 needs a post written that day or before. Time-sensitive items open: Dangote IPO refresh after SEC allotment (~11-17), Nvidia post after 11-17 earnings, final Eurozone October HICP 11-18, EPRA gas post refresh after the 11-14 announcement, Binance ZK proof refresh, UPI merchant-fee date recheck, emergency-kit "Japan" wording.

## 2026-11-16 (later) — iPhone tracker note added to the UPI apps post (Pocket Clear)

- A developer (Pocket Clear) emailed the contact inbox on 10-22 and 11-10 pointing out that the UPI post leaves iPhone users without a tracker, and offered screenshots and a free Pro account. Owner asked to add a short, hedged mention and to decline the free Pro offer.
- Added an "If you're on an iPhone" paragraph in `best-money-management-apps-for-upi-and-digital-payments-in-india` (before the Jupiter paragraph), plus a pointer in "Not a fit", `updatedDate: 2026-11-16`, and a footer line saying the note was added 16 November (the rest still dated 26 October). Facts come from the developer's site (pocketclear.app) and its App Store listing, labelled as the developer's description; free tier, no ads, on-device data, no bank login, UPI by manual logging or an iPhone Shortcuts automation / Android notifications, Pro features extra. Deliberately left out: user count (site says 43,000+, another page on it says 40,000+), ratings and "#1/#2" rankings (self-reported), prices (US figures). The paragraph discloses the developer contacted us and that we weren't paid, got no upgrade and haven't tested it with a live UPI account. Link is the plain App Store URL, no tracking or affiliate parameters.
- Not verified by us: the Shortcuts automation, any UPI auto-logging, the privacy claims. The owner can't test UPI from Ethiopia. Reply to the developer (decline free Pro, no promises) drafted in chat; not yet confirmed sent.
- Build clean (98 pages). Gotcha again: a local `npm run build` regenerates the tracked Pinterest feeds; reverted before committing.
- Still open on this post: UPI merchant fee date (recheck), NPCI 30% cap review by 12-31.

## 2026-11-10 — Evergreen batch 3 written and scheduled (4 posts, 11-12 to 11-15)

- Owner asked to continue after a usage-limit pause. Wrote and scheduled (pubDate): holiday budgeting `how-to-budget-for-the-holidays-and-gift-giving-without-debt` (budgeting, 11-12), `prepaid-travel-cards-vs-travel-debit-cards-which-to-carry-abroad` (travel-finance, 11-13), `how-to-protect-your-savings-in-a-high-inflation-country` (saving, 11-14), `how-to-find-and-cut-subscription-costs-youve-forgotten-about` (budgeting, 11-15). Each has hero, pin (viewed clean; saving pin accent is low-contrast but readable), hand-shortened X draft, worked example with invented numbers, queue entry marked published. Queue is now 40 pending. Schedule now: why-tech 11-10, P2P 11-11, then these four; nothing is written for 11-16 onward.
- Sources: holiday post uses CFPB 2017 (archived) and Kiplinger 2025-11-18 (NRF survey averages labelled as US survey data, 1-1.5% of income is Kiplinger's guideline only); travel cards uses CHOICE (AU, 2025-09, first ~100k chars read) and Wise AU (2026-01-29, provider blog); inflation post uses the IMF Katz speech (2026-08-07), GetPlu (2026-02-01, provider, country claims unverified) and Monevator (about 2011, reasoning only, no figures; the 2022 Cointelegraph feature was read but not used); subscriptions uses AARP (2026-10-20), Chime (2026-02-13, CNET survey figure is secondhand) and FTC (2024-09, updated 2025-12). Not fetchable: consumer.ftc.gov free-trial page (allowlist), bls.gov. No real card names or fees quoted. The high-inflation post follows the 10-11 standing direction (fiat and non-fiat, including stablecoins) with risks first and no picks.
- Still to do: re-add reverse links to the why-tech post (see the 11-09 later entry) once it is live on 11-10, and add reverse links from live posts to these four after each goes live (e.g. sinking-fund and gift-cards posts to the holiday post; ATMs-abroad, DCC and prepaid-cards posts to the travel cards post; what-inflation-reports-mean-for-your-budget and money-market posts to the inflation post; best-budgeting-apps-compared to the subscriptions post). Next same-day items: AI company IPOs (with the Anthropic disclosure line), falling currency, tariffs.

## 2026-11-09 (later) — Rescheduled two posts; evergreen batch started

- Owner hadn't realised the 11-09 post was already live (the scheduled bitcoin-vs-ethereum post), so `why-tech-stocks-and-crypto-are-falling-together` was moved to pubDate 2026-11-10 and the P2P apps post from 11-10 to 2026-11-11 (its footer date updated). The why-tech post is a snapshot as of 11-09 UTC afternoon and mentions the 11-10 CPI report as upcoming; if the deploy runs late on 11-10 it may need a one-line refresh once the report is out.
- The three reverse links added earlier from the volatility, recession and crypto-news posts to the why-tech post were REMOVED so they don't 404 before go-live. Re-add them after it goes live on 11-10 (volatility: end of Getting started; recession: after the Getting started list; crypto-news: Getting started step 2).
- Batch of four evergreen posts planned for 11-12 to 11-15: holiday budgeting, prepaid vs travel debit cards, protecting savings in a high-inflation country, forgotten subscriptions. Research started (CFPB 2017 holiday spending plan, Kiplinger 2025-11-18 gift budget with NRF survey figures, Wise AU 2026-01-29 travel card guide, CHOICE 2025-09 travel money cards, Cointelegraph 2022 stablecoin piece, Chime 2026-02-13 subscriptions); posts not yet written.

## 2026-11-09 — Why Tech Stocks and Crypto Are Falling Together (news-trends)

- Owner asked for a same-day article on why tech stocks and crypto are in a "slight downward move". Published `why-tech-stocks-and-crypto-are-falling-together` (news-trends, pubDate 2026-11-09), written the day of and labelled as a snapshot as of the afternoon of 11-09 UTC. Hero, `table` pin (viewed clean), hand-shortened X draft, queue entry added as published (not one of the pending keywords), reverse links from the volatility, recession and crypto-news posts.
- Framing note: the stock move was not "slight" (Nasdaq about -5.5% on Thu 11-05, worst day since April 2025), so the title and text say so plainly. Bitcoin's drop was milder (about -1% over 24h on 11-09, near $75,000; low about $73,761 late 11-08).
- Sources fetched: Fox Business 11-05 and 11-06 coverage (index moves, Nvidia -9.26%, SOX -12%, the AI/data-center/midterm explanation, eToro and Argent quotes; the 11-05 page's text and tables disagreed, text used and cross-checked against headlines), CoinDesk 11-09 (BTC low, >$1B liquidations: longs $913M, ETH $448M vs BTC $272M, Nvidia board investigation, Rubio on Iran talks), Fortune 11-09 (BTC about -1%, ETH about -5%, XRP about -12% on the week, Bitwise and Ned Davis quotes, June low below $60,000), TheStreet 11-09 (Nvidia down about 5%, indexes up), federalreserve.gov 10-28 (held 3.75-4.00%, 10-2, two dissenters wanted a hike), BYDFi CPI preview 11-04 (secondary: Oct CPI Tue 11-10 8:30 ET, December hike odds about 73-77%). NOT readable: CNN explainer, NBC, Bloomberg (headlines only), Quartz, Morningstar, bls.gov (allowlist). Neutral on politics; Nvidia intelligence-link reports labelled unconfirmed; no predictions or picks.
- To refresh: after the 11-10 CPI report and the 12-08/09 FOMC; Nvidia investigation outcome; whether the rebound held. Also: the bitcoin-vs-ethereum post (scheduled 11-09) and P2P post (11-10) are separate scheduled posts and unchanged.

## 2026-11-09 — GoatCounter cumulative snapshot saved (267 visits)

- Saved three cropped GoatCounter screenshots and a summary to `content-pipeline/analytics/` (`2026-11-09-traffic-summary.md`). Tab strip and address bar cropped off before saving, since the repo is public.
- 267 visits in 87 days: up from 128 (10-17) and 205 (10-26). About 4.4/day since 10-26. The 56-visit single-hour outlier (likely a crawler, between 10-17 and 10-26) is still in the data, so the real rate is somewhat lower.
- Search referrals growing: Google 21, Bing 15 (Bing sitemap submitted 10-26), chatgpt.com 4. Pinterest still about zero.
- Audience skews desktop (56% monitors, 6% Linux), which hints at some bot traffic. Ad-network conclusion unchanged: too early for Media.net; revenue at this volume would be negligible on any network.
- Open: check GoatCounter's per-hour view for the outlier day to confirm it is a crawler.

## 2026-11-04 — Scheduled deploy didn't fire (fixed), batch 2 written ahead, crypto-storage reverse links

- **Scheduled deploy skipped.** The 03:15 UTC cron did NOT run on 11-04 (no scheduled run at all by 07:20 UTC), so the crypto-storage post (pubDate 11-04) was not live. The previous day's scheduled run had started at 10:50 UTC, about 7.5 hours late. GitHub delays or drops cron runs. Fixed by hand (workflow_dispatch, run succeeded 07:24 UTC) and in code (commit 57bcb9e): `deploy.yml` now has crons at 03:15, 04:15 and 05:15 UTC. Re-running is harmless: each run rebuilds the same site from the same files, and nothing in `.github/workflows` triggers off a deploy (close-post-reminder is push-only, pin-preview and x-draft are PR-only). The auto-publish-trial workflow's daily 14:00 UTC schedule was removed in the same commit (manual `workflow_dispatch` only); the trial stays shelved.
- **Reverse links added** from `what-is-cryptocurrency-...`, `how-to-read-crypto-news-without-getting-burned` and the Binance post to `how-to-store-crypto-safely-...` (live 11-04).
- **Re-sequenced the schedule (one post per day):** recession 11-05, travel credit cards 11-06 (was 11-05), term deposits 11-07 (was 11-06), BNPL 11-08, bitcoin/ethereum/stablecoins 11-09, P2P apps 11-10. Footers of the two moved posts updated. Full-date test build (`SITE_NOW=2026-11-10`): 93 pages, 0 scheduled, 600 internal /blog links checked, 0 broken. Normal build: 87 pages, 6 scheduled.
- `what-a-recession-actually-means-for-your-personal-finances` (news-trends, pubDate 11-05, keyword 71). Written the day before on purpose because it quotes current figures. Sources fetched 11-04: NBER dating FAQ (definition, depth/diffusion/duration, rejects the two-quarter rule), FRBSF Dr. Econ, BEA advance Q3 2026 GDP (released 10-29: +3.4% annualized, Q2 +2.2%), BLS September 2026 jobs (released 10-02: +29,000, unemployment 4.2% up from 4.1%, July revised to -10,000, August +133,000, 12-month average +45,000; October report due 11-06), CMC Markets UK guide (2026-04-09, updated 05-20: ONS two-quarter rule, unemployment lags, prices no consistent pattern), SoFi prep guide (2026-06-15: six months, $50/month start), DOL unemployment-insurance page. NOT fetchable: nber.org data page (allowlist). Worked example is invented (2,800 costs, 5,000 savings, 1,100 benefits: about 2.9 months, or 4.2 months after trimming to 2,300; run in code). No prediction made; the post says so. **REFRESH after the 11-06 jobs report** (the "right now" section and the footer date) if it lands before or soon after publication, and again if a quarter of falling GDP is reported. Link to term deposits was removed because that post goes live two days later.
- `buy-now-pay-later-explained-how-it-works-and-how-it-affects-your-credit` (credit, 11-08, keyword 76). Sources: PBS NewsHour 2025-06-05, AP via ABC7 2025-06-26 (FICO BNPL scores, Affirm reporting to Experian since April 2025, FICO/Affirm study of 500,000+ borrowers, average loan about $135), Digital Transactions 2025-09-02. All over a year old, so the footer says to check current terms; CFPB's own pages not used (figures second-hand via PBS). The PBS line that the current CFPB won't enforce the multi-fee rule is dated "as of June 2025" in the post. Worked examples invented (three pay-in-four plans = 130 every two weeks, 520 total; 1,200 loan at 20% over 12 months = 111.16/month, 133.94 interest; both run in code). To refresh: whether FICO's BNPL scores are live at lenders, any current CFPB/BNPL rule.
- `bitcoin-vs-ethereum-vs-stablecoins-whats-the-difference` (investing-basics, 11-09, keyword 77). Crypto YMYL rules followed (risk-forward, no picks, no predictions, no prices). Sources: SoFi comparison 2026-01-16, Kiplinger stablecoins (updated 2025-06-18), The Block GENIUS Act explainer (2026-06-26, updated 08-04: 1:1 reserves, $1 redemption, monthly reports, signed 2025-07-18, effective earlier of 120 days after final rules or 2027-01-18). The Act's text, SEC/CFTC and central-bank pages were not fetched (Bankrate fetch returned a landing page). Stablecoin-use-in-currency-swing-countries line is general background and the footer says so. Worked example invented (1,000 tokens at 0.97 = 970; at 0.60 = 600).
- `best-peer-to-peer-payment-apps-compared-venmo-cash-app-zelle-and-paypal` (app-comparisons, 11-10, keyword 78). Provider pages (Zelle, Venmo, Cash App, PayPal) were NOT on the allowlist, so the post is criteria-based with NO fee or limit figures, built from WealthVieu (2026-03-12, updated 10-25), Primeway FCU (undated) and eco.com (Oct 2026); the footer says sources disagree on some figures. Covers how each works, where fees appear, buyer protection, Reg E vs authorized scam payments, and (per the 10-11 standing direction) a "beyond the big four" section: Wise/Revolut (no figures), local wallets, phone wallets, and crypto/stablecoin transfers. Example fee numbers (3%, 1.5%) are invented and labelled. To improve: fetch each provider's own fee page when reachable (screenshots from the owner would work) and add real figures.
- Heroes, `table` pins (all four viewed clean, titles fit) and hand-shortened X drafts (three were truncated mid-sentence by the script) done; queue marked published for keywords 71, 76, 77, 78 (44 pending). Post the X drafts on each go-live day.
- Still to do after go-live: reverse links from LIVE posts to the scheduled ones (travel credit cards from how-to-manage-money-while-traveling-abroad, dynamic-currency-conversion and secured-credit-cards; term deposits from high-yield-savings-accounts-explained and money-market-accounts-explained; BNPL from gift-cards, secured-credit-cards and the credit-score posts; recession from what-inflation-reports-mean-for-your-budget and the two Fed posts; bitcoin/ethereum/stablecoins from what-is-cryptocurrency and multi-currency wallets; P2P from digital-wallets-compared and prepaid cards). Queue is now: AI company IPOs (same day, with the Anthropic disclosure line), falling currency, holiday budgeting, Singapore CPF, prepaid vs travel debit cards, high-inflation savings, international transfer services, gold, tariffs, and so on.

## 2026-11-03 (later) — Scheduled batch 1: crypto storage (11-04), travel credit cards (11-05), term deposits vs HYSA (11-06)

- Written ahead using the scheduled-publishing flow (see the 2026-10-31 entry). Posts go live on their `pubDate` via the daily 03:15 UTC deploy; the push deploy leaves them out. All three are evergreen and quote no current rates, fees or offers. Keyword indexes 72, 73, 75 marked `published` in the queue now so the order keeps moving; heroes, `table` pins (all viewed clean), and hand-shortened X drafts done. Post the X drafts on the go-live day.
- `how-to-store-crypto-safely-wallets-exchanges-and-common-scams` (investing-basics, pubDate 2026-11-04). Sources fetched: SEC investor bulletin "Crypto Asset Custody Basics for Retail Investors" (2025-12-12: keys not coins, hot/cold, self vs third-party custody, questions for a custodian, commingling, rehypothecation) and the FTC 2021 crypto-scam release (old figures, used only as an example and labelled so). Crypto YMYL rules followed (risk-forward, no products, no picks, no predictions). Links to the live Binance, what-is-cryptocurrency, crypto-news and multi-currency posts.
- `travel-credit-cards-explained-points-miles-and-foreign-transaction-fees` (travel-finance, pubDate 2026-11-05). Sources: The Points Guy foreign-transaction-fee guide (published 2025-06-03, modified 2025-07-18: about 3%, network about 1% plus bank 1-2%, DCC advice, issuers with no fee) and Credit Karma (updated 2026-10-30: 2.7-3%, about $3 per $100, annual fees, bonus spend, carry two networks, fee can hit some home-country online orders). The points-vs-miles split is general knowledge, labelled as a rule of thumb. The break-even example is invented. No offers, card names beyond issuer-level fee remarks, or per-point values. 10-11 standing direction handled by a short section pointing to multi-currency wallets and prepaid cards.
- `term-deposits-vs-high-yield-savings-accounts-which-fits-which-goal` (saving, pubDate 2026-11-06). Sources: GOBankingRates CD vs savings (2026-04-13: 3 months to 5 years, 90-day-interest penalty example, no-penalty CDs, ladders, 7-10 day grace period) and Vanguard HYSA vs CD vs money market (2025-06-13: FDIC/NCUA $250,000 per depositor per bank per category, brokered CDs). Worked example uses invented, simplified numbers (arithmetic checked: 350/400/450, penalty about 99, net about 34 after four months). No rates quoted.
- NOT fetchable this session: FDIC deposit insurance page and CFPB pages (not on the allowlist), so the insurance figure and CD rules come from Vanguard/GOBankingRates and the footers say so.
- Reverse links from LIVE posts to these three are deliberately NOT added yet (they would 404 until each date). TODO after go-live: crypto storage from what-is-cryptocurrency, how-to-read-crypto-news-without-getting-burned and the Binance post; travel credit cards from how-to-manage-money-while-traveling-abroad, dynamic-currency-conversion and secured-credit-cards; term deposits from high-yield-savings-accounts-explained and money-market-accounts-explained.
- Time-sensitive: foreign-fee figures (Points Guy is from 2025); SEC bulletin stable. Recession and AI IPO posts stay same-day; if either is written on 11-04 to 11-06, shift the later evergreen `pubDate`s back a day.
- Queue: 48 pending after this batch. Next in order: recession (same day), AI company IPOs (same day), buy now pay later, bitcoin vs ethereum vs stablecoins, P2P payment apps.

## 2026-11-03 — The Dangote Refinery IPO Explained: How a Mega IPO Works (investing-basics)

- Published `the-dangote-refinery-ipo-explained-how-a-mega-ipo-works` (keyword index 70), `table` pin (Offer / Price / Float; 4-line title fits, viewed clean), hero, X draft hand-shortened (196 characters). Previous post 11-02; nothing skipped. Reverse links added from etfs-vs-mutual-funds and stock-market-indices-explained. Written the day of, snapshot "as of November 3, 2026".
- Sources fetched today: Nairametrics 2026-10-27 (commitments, 119 countries, 10-share minimum, greenshoe), Reuters via CNBC Africa and Hydrocarbon Processing 2026-10-28 (about 6.4 trillion naira orders, three times target, over 2 million investors, listing "later in November", greenshoe unconfirmed), Le360 2026-10-29 (mixed-success read, 10 million retail goal vs about 2 million, UEMOA rules, GDRs in Kenya, Ethiopia, Uganda, 3.3% float, $47-49B value), Rio Times 2026-11-01 (draft allotment to SEC 11-10, approval expected 11-17, refunds within 5 business days, shares within 15 business days), Daba tracker and Daba outside-Nigeria guide (Sept-Oct), Cowrywise guide 2026-09-09 (risks, revenue/feedstock currency mix, dividend and bonus-share proposals). NOT fetchable: nation.africa (robots), the Nigerian SEC, NGX and the prospectus itself; no search result newer than 11-01.
- Judgment calls: total orders, greenshoe and subscriber counts are labelled unofficial/unconfirmed; listing date stated as conflicting (Reuters "later in November" vs 15 business days after a mid-November allotment, i.e. December); valuation labelled press-reported (Daba's own figures do not reconcile); the oversubscription example (1,000 shares, 40% scaled back) is labelled illustrative because no basis of allotment is published; Cowrywise's profit and margin claims and Le360's $4.73B nine-month profit are attributed, not asserted. No price view, no pick, no broker recommendation (Daba named only as a reported route). Ethiopia mentioned only via Le360's GDR remark.
- REFRESH after: SEC approval of the allotment, the final amount raised and greenshoe decision, the first trading day and ticker, any official order-book figures. Update the "Last updated" footer, the "What happens next" section and the demand list.
- Next pending in queue order: what a recession actually means for your personal finances (news-trends; time-sensitive figures, check same day), then crypto storage. 51 pending after this post.

## 2026-11-02 — How to Build a 3-Day Emergency Kit on a Budget (news-trends)

- Published `how-to-build-a-3-day-emergency-kit-on-a-budget` (keyword index 69, the emergency stockpile item), `table` pin (Water / Time / Pace; 3-line title fits, viewed clean), hero, X draft hand-shortened (script output was too long; now 191 characters). Previous post 11-01; nothing skipped. Reverse links added from how-much-emergency-fund and how-to-build-a-sinking-fund-for-irregular-expenses.
- Sources fetched today: Latin Times (UK Be Ready launch 2026-10-22, three days, 3 L water per person per day, cash, gradual buying, ministers say no specific threat), IBTimes (Japan: request planned 2026-11-02 at the disaster agency launch, at least three days and a week preferred, disaster reasons not war), Business Today 2026-10-27 (Japan and UK, scenarios cited), news.save.ch (Swiss FONES calculator, undated), Eugene OR city budget-kit guide (1 gallon per person per day, 3 days, build over time, reuse soda bottles, replace non-commercial water about every 6 months). NOT fetchable: gov.uk, Ready.gov (allowlist), Express & Star cost article, ready.dc.gov kit page text. So quantities come from secondary reports and a US city guide, and the post says so in its footer.
- Judgment calls: no cost figures quoted (none verified); sample six-week plan and the 36 L household-of-four sum are labelled illustrative/computed; the Pentagon FORTRESS, Russian trawler and Volt Typhoon items from the 10-31 brief were left out (unverified); the Newsweek country map from the brief was not re-fetched, so no per-country day counts beyond UK, Japan, Swiss and US-city guidance are stated. One fetched article named a UK Defence Secretary and a "1,000 days" remark that don't match the 10-31 brief; left out as unverified.
- Japan's request was PLANNED for today; no source confirming it was actually issued or its final wording was found. REFRESH: confirm the Japan request and wording, check gov.uk Be Ready and Ready.gov pages for current quantities when reachable, update the "Last updated" footer.
- Next pending in queue order: the Dangote refinery IPO (time-sensitive, write the day of or the day before), then recession. 52 pending after this post.

## 2026-11-01 — The Binance Hack Explained: What Happened and What It Means for You (news-trends)

- Published `the-binance-hack-explained-what-happened-and-what-it-means-for-you` (keyword index 68, first of the queued news items), `table` pin (Stolen / Cause / Lesson; 4-line title fits, viewed clean), hero, X draft hand-shortened (script output was 278 characters). Previous post 10-31; nothing skipped. Reverse links added from how-to-read-crypto-news-without-getting-burned and what-is-cryptocurrency. Written the day of, as planned, with a snapshot line "as of the morning of Nov 1 (UTC)".
- Sources: the owner supplied screenshots of Binance Square (Binance News profile: phased-withdrawal announcement, "$6B already covered", PoR snapshot and ZK proof due Tue Nov 3 UTC, new PoR wallet addresses, replenishment 80% to 90% to 95%, FBI attribution post, CZ posts incl. a faked chat screenshot), the CNBC article (published 2026-10-31 12:03 EDT, updated 18:27 EDT) and Reuters (2026-11-01 09:49 GMT+3, updated). Fetched earlier (2026-10-31/11-01): TRM Labs post 2026-10-29, Cointelegraph live timeline (last modified 10-30 20:44 UTC), Forbes 10-30, Yahoo Finance 10-30 (x2), Analytics Insight 10-31. Binance's own pages were NOT fetchable (allowlist), so Binance statements are read from the screenshots.
- Key judgment calls: attribution is now FBI-stated (late Sat 10-31), with Reuters noting a Trump remark that the US was "still not certain"; cause kept as preliminary (laptop plus "additional points of breach", TRM's EIP-7702 / signing-infrastructure theory labelled as TRM's assessment); "covered" explained as replaced with Binance's own money (SAFU about $1B, half to be used, futures insurance fund, treasury), NOT recovered; frozen about $3B is not recovered. The coverage table (80/90/95% of $6.3B) and the 48% frozen share were computed in code and labelled illustrative. Scale table is CNBC's chart. Source conflicts (6.3 vs 6.36bn; first phase "15 networks" vs "15 cryptoassets") are stated in the post, not resolved.
- Left out on purpose: market prices and moves, any prediction, any exchange recommendation, the separate B14g/CORE incident (no link to Binance established), anything about named individuals beyond their public statements.
- REFRESH after: later withdrawal phases, the full zero-knowledge proof of reserves (Binance says Tue 2026-11-03 UTC; Cointelegraph earlier said Monday), Binance's full incident report, and the 100% coverage announcement. Update the "Last updated" footer, the coverage table and the "What is still unknown" list when you do.
- Next pending in queue order: emergency stockpile advice (write the day of; Japan's request is due 2026-11-02), then the Dangote IPO, then recession. 53 pending after this post.

## 2026-10-31 (later) — Scheduled publishing built: write ahead, posts go live on their pubDate

**Why:** frequent power outages on the owner's side skipped days (the old flow only published when a push happened that day). Writing and publishing are now decoupled, with no paid API and no unattended generation.

**How it works**
- A post is live when `draft` is false AND its `pubDate` has arrived (midnight UTC of that date). The rule is one function, `src/lib/published.mjs` (`isLive`), used by the homepage, pillar pages, `blog/[slug]` and the Pinterest feed generator. Past or today's dates behave exactly as before. The sitemap walks the built pages, so it follows automatically.
- `scripts/prune-unpublished-assets.mjs` (runs in `postbuild`) deletes `dist/pins/<slug>.png` and `dist/heroes/<slug>.png` for posts not live yet, so scheduled images are not reachable by URL early. It prints the list of scheduled posts on every build.
- `deploy.yml` now also runs on a daily cron, `15 3 * * *` UTC (06:15 Addis Ababa), so a post dated D goes live in that morning's build with nobody at the keyboard. GitHub cron can run some minutes late, and GitHub pauses scheduled workflows after about 60 days with no repo activity (not a worry while we push regularly).
- `daily-post-reminder.yml` no longer asks "was a file added today"; it runs `scripts/post-live-today.mjs` ("does a non-draft post carry today's pubDate?"). `close-post-reminder.yml` is unchanged.
- Test `SITE_NOW=YYYY-MM-DD npm run build` (or the same variable on `post-live-today.mjs`) pretends it is that date. Tested 2026-10-31 with a dummy post dated 2099-01-01: hidden from the page tree, pins, heroes, sitemap, homepage, pillar page and feed on a normal build, and present with `SITE_NOW=2099-01-02`. Dummy removed; build is back to 83 pages.

**How to write ahead (checklist for a batch session)**
1. Write each post as usual, but set `pubDate` to its go-live date (one post per day, in queue order, starting from the first day with no live post). Everything else (hero, pin, hand-edited X draft, reverse links, keyword-queue `published`, NOTES entry) is done at write time.
2. Mark the keyword `published` in the queue when the post is written, so the queue order keeps moving. Reverse links added now may point to posts that are not live yet; only link to posts that go live earlier or on the same day, or the link will 404 until its date.
3. Push to main. The push deploy leaves future posts out; the daily 03:15 UTC deploy adds each one on its date. After a batch, check the build log line "scheduled posts not yet live: N".
4. Only batch evergreen posts. News and time-sensitive posts (Binance hack, stockpile advice, Dangote IPO, AI IPOs, recession, anything quoting current figures) are written the day before or the day of, and re-verified. Keep a buffer of about one week for finance topics, not longer.
5. A scheduled post can be edited any time before its date (change `pubDate` to move it).

**Known limits**
- The repo is public, so a scheduled post's markdown, `x-drafts.md` entry and `keyword-queue.json` are readable on GitHub before the date. Only the live site hides it.
- The X draft file lists scheduled posts early; post them on the day. Pinterest feed entries appear only once live, so pins publish on schedule via the feed (still about 24h later on Pinterest's side).
- Skipped days from before this change are not back-filled (existing policy).

## 2026-10-31 (later) — Queued three timely investing posts: Dangote IPO, AI company IPOs, tokenization (54 pending)

- Owner asked to add the Dangote IPO, the upcoming AI-company IPOs and recent country tokenization moves. All three are pillar investing-basics. Placement: Dangote right after the stockpile post (3rd in line), AI IPOs right after the travel-credit-cards post, tokenization at the END (evergreen explainer). The rest of the queue was not reordered. 54 pending.
- **Disclosure, important:** Anthropic (an AI company reported to be preparing an IPO) is also the maker of the assistant that writes these drafts. The AI IPO post must carry a plain disclosure line, stick to filings and named press reports, give no opinion on any company, no prediction, no "should you buy", and treat all AI names evenly.
- **Dangote brief (as of 2026-10-31, re-verify):** fetched allAfrica/Daba Finance 2026-10-27: offer of 4.1 billion ordinary shares at N525, aiming to raise about N2.15 trillion; opened 2026-09-14, originally closing 10-13, SEC (Nigeria) approved an extension to 10-27; applications from 120 countries incl. all 54 African countries; called "The People's IPO", sold via banks, stockbrokers and fintech platforms; no raised amount, listing date or exchange given on that page. Headlines only (not fetched): "closes $1.6bn IPO", "$4.78bn in orders", "three times oversubscribed" (African Business, Legit.ng, Businessfront), earlier reports of multi-exchange plans. Need: final amount raised, allocation, listing date and venue, lock-ups, retail allotment rules, how a foreign retail investor can buy. Keep neutral, no price calls. The owner is in Ethiopia: say clearly what is and is not open to non-Nigerian retail investors, only from sourced pages.
- **AI IPO brief (as of 2026-10-31):** one fetched page, Dealroom (updated 2026-10-29, pipeline status as of 10-14), which itself has internal conflicts. Listed and investable: SpaceX (Nasdaq, priced June 2026; space/AI-adjacent, not a pure AI company), Cerebras (Nasdaq, priced 2026-05-13), SK hynix US ADS (priced 2026-07-09). Reported only: Anthropic confidential filing (reported June 1), Bloomberg (Oct 1) said marketing could start the week of Nov 9 with a listing before Thanksgiving, NPR headline 2026-10-26 says it filed (page not fetched, valuation figures in the Dealroom page conflict: about $965B vs "up to $2T target"); OpenAI confidential S-1 confirmed by the company on 2026-06-08, CEO says 2027; Databricks not filed, deferred; Discord rumored. Press-reported timing is NOT confirmed timing; label it. Verify from SEC EDGAR/company statements on the day. Cover: what an IPO is, what a prospectus/S-1 shows, lock-ups, why first-day pops are not guaranteed, concentration risk, how retail can access (brokerage allocations, IPO access apps), and that unprofitable high-valuation firms carry high risk.
- **Tokenization brief (fetched 2026-10-31):** CoinDesk 2026-10-25 (Latvia: economics minister Valainis says rules possibly in H1 2027, government bonds on the priority list, commercial property a good start, legal assessment still ongoing; Slovenia issued a EUR 30M digital sovereign bond in July 2024). Coinpaprika 2026-10-12 survey (secondary source; check primary regulators): Switzerland DLT Act in force 2021, World Bank CHF 200M digital bond 2024; Singapore MAS guide updated 2025-11-14 and a S$1M tokenised MAS Bill auctioned 2026-09-21; UAE (Dubai VARA rules revised 2025-05-19, DIFC, ADGM approvals); Hong Kong SFC circulars (2023, updated 2026-04-20; pilot, retail access via licensed platforms), stablecoin licences 2026-04-10; Luxembourg blockchain laws I-IV and a CSSF FAQ 2026-10-02. Explain: what tokenization is, what it is not (not a new asset, same legal rights are the point), risks (liquidity, custody, platform risk, rights differ by structure), why governments do it. No picks, no predictions, follow crypto YMYL rules. Add Africa/Asia angle only where a primary source exists.

## 2026-10-31 (later) — Queue extended by 12 Africa/Asia, crypto and travel topics (51 pending)

- Owner asked for more Africa/Asia-focused, crypto and travel topics, WITHOUT reordering the existing queue. Appended 12 after the previous 14, interleaved by pillar. Africa: rotating savings groups (ekub/chama/susu), how to send money to Africa, currency controls and foreign-currency accounts. Asia and Middle East: GCash and Maya (Philippines), Vietnam nomad money, opening a UAE bank account as an expat. Crypto: proof of reserves (follows the Binance post), how to send crypto safely, getting paid in crypto as a freelancer. Travel: cash-heavy countries, hotel/rental-car card holds abroad, tourist money scams.
- Writer reminders: all country-specific posts need real-source verification on the day (regulator/central-bank or official pages first; say plainly when a source could not be fetched); no remittance or wallet fee figures unless fetched that day; crypto posts follow the 10-08 YMYL guidance (risk-forward, no picks or predictions); savings-group post should cover how they work and the risks (organizer trust, no deposit insurance, no legal recourse in some places) without claiming legal specifics per country that were not sourced.

## 2026-10-31 (later) — Queue extended by 14 evergreen topics (39 pending)

- Owner asked for more article topics. Appended 14 to the END of the queue, interleaved so no two neighbours share a pillar: credit 3 (card interest/APR, balance transfers, credit freeze and identity theft), app-comparisons 2 (expense-splitting apps, savings apps), saving 2 (house down payment, savings buckets), news-trends 2 (bank failures and deposit insurance, first 30 days after a layoff), budgeting 2 (grocery costs, monthly money review), investing-basics 2 (bonds and interest rates, robo-advisors), travel-finance 1 (card lost/frozen/blocked abroad). Checked against all published and pending keywords for overlap; none duplicated.
- Writer reminders: country-specific posts need real-source verification; for the frozen-card and expense-splitting/savings-app posts the 10-11 standing direction applies (include lesser-known options and apps that handle several currencies, fiat and crypto, with the crypto YMYL guidance). The bank-failure post should state deposit-insurance limits only from the regulator's own page, per country.

## 2026-10-31 (later) — Queued: emergency stockpile advice, 3-day kit on a budget (news-trends), with a research brief

- Owner asked to queue a post on the wave of government "stock up on supplies" advice. Inserted as keyword "emergency stockpile advice: how to build a 3-day kit on a budget" right after the Binance post (ahead of the recession post). 25 pending after this.
- Brief, as of 2026-10-31 (re-verify on the day; fetched pages only): Fortune 2026-10-26 (UK "Be Ready" campaign launched 2026-10-22: about 3 L water per person per day, no-cook food, torches, power banks, first-aid, wind-up radio, pet supplies, cash in case cards/ATMs fail; three days; first stage of a three-year programme; the UK has published preparedness guidance since May 2024; the Defence Secretary spoke of threats from hostile states and cyberattacks; Pentagon "FORTRESS" and a reported, not finalised, plan for 90 days of base self-sufficiency came from Fox News Digital citing internal documents; Fortune says no target country named and neither government says war is imminent). Seoul Economic Daily 2026-10-27 (Japan's disaster minister plans an "urgent request" on 2026-11-02 for at least 3 days of food, water and toilet supplies, a week if possible; reasons are earthquake and eruption risk, not war). Newsweek map (updated 2026-10-29: 72 hours in France, UK, Canada, Japan, Mexico, Netherlands; about a week Sweden/Norway; up to 10 days Germany; US "several days"; reasons cited: war, extreme weather, cyber threats). The Telegraph via Yahoo 2026-10-26 (UK shelves of water, soup, batteries and radios sold out or low; storms may explain part of the rise).
- Not verified: CNN, NPR, CNBC pages were blocked. Speculative links (Russian trawlers, Volt Typhoon, "war is coming") are NOT established: keep them out or label them clearly as reported speculation.
- Writer guidance: money angle, calm tone, no fear-selling. Cover what governments actually say (about 72 hours, sometimes a week or two), a budget way to build a kit over several weeks, rotating food you already eat, water per person per day, cash on hand in small notes for card/ATM outages, medication and documents, and not panic-buying or hoarding (it empties shelves for others and costs more). Use official preparedness pages (Ready.gov, UK gov.uk Be Ready, local equivalents) for quantities, and state that the post is not predicting any event. Add a short non-US note since readers are international; cross-link how-much-emergency-fund and the sinking fund post.

## 2026-10-31 (later) — Queued: the Binance hack explained (news-trends), with a research brief

- Owner asked to add "the recent Binance hack" to the news-trends pillar. Inserted as keyword "the binance hack explained: what happened and what it means for crypto users" at the front of the pending list (ahead of the recession post), because it is time-sensitive. 24 pending after this.
- Brief, as of 2026-10-31. RE-VERIFY every figure on the day of writing; the story was still developing. Fetched: TRM Labs post dated 2026-10-29 (figures as of 2026-10-30 00:30 UTC). Headlines seen in search only, NOT fetched (CNBC, CNN, NPR, NBC, Bloomberg pages blocked or failed): about $6.3 billion, called the largest crypto theft on record; Binance suspended deposits and withdrawals; North Korea suspected.
- TRM's account: about USD 6.36bn moved out of Binance wallets across ten blockchains on 2026-10-29 (about 6.23bn at later prices), roughly four times the 1.5bn Bybit hack. Likely cause per TRM (its assessment, not confirmed): compromise of Binance's hot wallet signing infrastructure; on Ethereum an EIP-7702 delegation turned a hot wallet into a sweeper using pre-signed authorizations. Attributed with "high confidence" to TraderTraitor (North Korea), on-chain/off-chain intelligence plus similarity to Bybit and KelpDAO; the FBI previously named the same group for Bybit. About 2.7bn frozen by Tether, Circle, Ripple, World Liberty Financial and Arbitrum's Security Council; attacker reportedly still holds about 2.4bn beyond issuer reach. Binance says user funds are safe but had not published a root cause (per TRM).
- Not verified: Binance's own statement, whether deposits/withdrawals have resumed, reserves/SAFU details, market moves, regulator responses. An early Yahoo headline said "$2 billion outflow", so early figures conflicted; use the latest sourced number and say it may change. The BNB Chain 2022 exploit and the 2019 $40M hack in search results are different, older events; mention only as history if at all.
- Writer guidance: follow the 10-08 crypto YMYL rules (risk-forward, no predictions, no coin picks, no exchange recommendations); attribute attribution claims ("blockchain intelligence firms say"), keep confirmed vs alleged separate; give timeless takeaways (exchange custody risk, not-your-keys, no deposit insurance for exchange balances, scam waves after big hacks: fake "recovery" and "compensation" messages), cross-link how-to-read-crypto-news-without-getting-burned, what-is-cryptocurrency and multi-currency wallets. No fresh trading advice.

## 2026-10-31 — Best Prepaid Cards Compared: Fees, Limits, and Who They Suit (app-comparisons)

- Published `best-prepaid-cards-compared-fees-limits-and-who-they-suit` (keyword index 67), `table` pin (Fees / Register / Insured?; 4-line title fits, viewed clean), hero, X draft hand-shortened (script output had a stray "19-" prefix and was long). Previous post 10-30; nothing skipped. Reverse links added from gift-cards-and-your-budget and best-multi-currency-wallets-compared.
- Sources (2026-10-31, fetched): CFPB "types of fees prepaid cards charge" (fee list; short-form packaging chart; last reviewed 2024-10-31), CFPB "Is the money on my prepaid card FDIC insured" (look for "Your funds are eligible for FDIC insurance"; registration generally needed; pooled account; last reviewed 2023-08-28), CFPB "Choose the right card" (registration, error resolution for registered/payroll/some government benefit cards, gift cards lack the rule's protections, packaging being phased in; modified 2024-12-12), Orrick summary of the final rule (published 2016-10-25: short/long form, Regulation E, overdraft/credit structure).
- Gaps: the CFPB "know your rights" page had no content and the FDIC prepaid page did not load, so FDIC points rest on the CFPB page only. CFPB calls it the "2019 prepaid rule" while Orrick (2016) gives a 2017 effective date, so the post gives no effective date and says to check current rules. No real card names, fees or limits quoted. The "prepaid doesn't build credit" line is general knowledge, not sourced. Crypto-funded and travel/multi-currency sections are deliberately general (10-11 standing direction), with no product recommendations; the crypto-card point is unsourced beyond the earlier posts.
- Worked example is made up and run in code (Card A $5/month vs Card B $1/purchase; equal at 5 purchases; yearly $60 vs $36 at 3/month and $240 at 20/month).
- Next pending keyword: what a recession actually means for your personal finances (news-trends); 23 pending. Keep the news-trends rule: cite current figures only from fetched sources.

## 2026-10-30 — 6-Month Savings Challenge Templates That Actually Work (budgeting)

- Published `6-month-savings-challenge-templates-that-actually-work` (keyword index 66), `table` pin (Ladder / Flat / Percent; 4-line title fits, viewed clean), hero, X draft hand-shortened (script truncated mid-sentence). Previous post 10-29; nothing skipped. Reverse links added from how-to-build-a-sinking-fund-for-irregular-expenses and best-ways-to-automate-your-savings. Build clean (82 pages).
- Sources (2026-10-30, fetched): NerdWallet 52-week challenge guide (last updated 2025-01-03: $1 to $52 = $1,378, reverse version may earn slightly more, fee-free account, emergency fund first, deposit what you can if a week is missed), Chase 52-week page (undated: reverse avoids big holiday deposits, fixed $26.50/week matches the total, automate, slips-of-paper variant), CFPB Project Catalyst announcement (Dec 2014: pilot of a separate savings sub-account on a prepaid card; reports no results, so the post says so). Bankrate's page was only a teaser and was not used.
- All template totals computed in code and labelled illustrative (26-week +$2 ladder = $702, +$1 = $351, +$5 = $1,755; flat $20-$50/week = $520-$1,300; monthly $50 ladder = $1,050; 1-6% of $3,000 take-home = $630). No savings rates or fees quoted. Deliberately stated that no study of completion rates was found, so no "doubles your savings" style claims.
- Next pending keyword: best prepaid cards compared (app-comparisons), index 67. Apply the 10-11 standing direction (lesser-known options, fiat and non-fiat) and the multi-currency framing.

## 2026-10-29 — How to Invest in Commodities: The Main Ways and the Risks (investing-basics)

- Published `how-to-invest-in-commodities-the-main-ways-to-get-exposure-and-the-risks` (keyword index 65), `table` pin (Physical / Futures funds / Producer stocks; 4-line title fits, viewed clean), hero, X draft hand-shortened. Previous post 10-28; nothing skipped. Reverse links added from etfs-vs-mutual-funds and what-is-cryptocurrency.
- Sources (2026-10-29, fetched): CFTC customer advisory on commodity ETPs and funds (undated page, written around the 2020 pandemic: futures not ownership, roll costs, tracking error, commodity-specific risks, check operator registration, be skeptical of recession-outperformance claims), FINRA Regulatory Notice 20-14 (2020-05-15: ETPs track futures not spot, contango/backwardation, leveraged/inverse unsuitable for buy-and-hold), SEC Investor Bulletin on ETNs (2015-12-01: unsecured issuer debt, credit risk, daily reset, premium/discount to indicative value), etf.com tax page (undated, uses old rates, so NO tax rates quoted; post only says treatment varies by structure and country).
- Gaps: all three primary sources are 2015-2020, so the post says so in its footer and quotes no current prices, fees or rates. Bankrate's how-to-invest-in-commodities URL returned an unrelated index page and was not used. Physical-metal dealer spread/storage points are general knowledge, not sourced. The roll-cost example is labelled made-up. Followed the 10-08 YMYL guidance (risk-forward, no predictions or picks). Gold is its own queued post (index 81), so gold-specific detail was left for it. Next pending keyword: 6-month savings challenge templates (budgeting), index 66.

## 2026-10-28 — Dynamic Currency Conversion: Why to Decline It (travel-finance)

- Published `dynamic-currency-conversion-why-to-decline-it-and-how-to-avoid-it` (keyword index 64), `table` pin (Choose / Decline / Check; 3-line title fits), hero, X draft kept as generated (about 235 characters). Previous post 10-27; nothing skipped. Reverse links added from how-to-manage-money-while-traveling-abroad and how-to-use-atms-abroad-without-overpaying-in-fees. Build clean (80 pages).
- Sources (2026-10-28, fetched): Visa traveler page on DCC (merchants/ATMs must not choose for you, must show both amounts, rate and fees, no font/color nudging; report pressure to the issuer), NerdWallet foreign transaction vs currency conversion fees (FTF about 3%; card network rates comparable to market, DCC considerably worse; 2016 study), Card Ratings (3-5% DCC markup, separate from and on top of FTF, hotel and ATM advice, about $30 per $1,000), OneMileAtATime (July 2026: 12.95% ATM example, card DCC 1-5% but "often more than 3%" elsewhere, so the source is internally inconsistent), Wise ATM guide (examples about 6-7% over mid-market), European Parliament summary of Regulation (EU) 2019/518 (markup over ECB reference rate, applied from 15 Dec 2019; summary does not say it covers merchant-offered DCC at terminals or ATMs, so the post says not to assume protection).
- Not used: Doctor of Credit (dated 2014; its "Discover and Amex don't use DCC" claim is old and unverified, so left out). The Bankrate DCC page did not load. The worked example is run in code with an assumed 1 EUR = $1.15 and labelled illustrative (rows: $230.00, $236.90, $236.90, $241.50, $248.74). The "void and re-run" tip is general practice, hedged in the post.
- Writer reminder (10-11) applied via a short multi-currency account / crypto-card section with no fee figures. Next pending keyword: how to invest in commodities (investing-basics), index 65; apply the crypto/commodity YMYL guidance (risk-forward, no predictions or picks).

## 2026-10-27 — Money Market Accounts Explained: How They Differ From Savings (saving)

- Published `money-market-accounts-explained-how-they-differ-from-savings-accounts` (keyword index 63), `table` pin (Insured / Checks / Rate), hero, hand-shortened X draft. Pin viewed (5-line title fits). Previous post 10-26; nothing skipped. Reverse link added from high-yield-savings-accounts-explained.
- Sources (2026-10-27, fetched): FDIC "Understanding deposit insurance" ($250,000 per depositor, per insured bank, per ownership category; MMDAs covered; BankFind), Federal Reserve press release 2020-04-24 (six-per-month limit deleted from the "savings deposit" definition; page does not say whether banks may keep their own limits or mention MMDAs), Morrison Foerster 2020-04-28 summary (rule covers savings and money market accounts, permissive, some institutions may keep a numeric limit), Investor.gov money market fund bulletin dated 2024-11-04 (not FDIC-insured, may break the buck, bank MMDAs are insured), Bankrate MMA vs MMF page (MMAs often have debit card/checks).
- Rates are rounded and illustrative: Bankrate's national-average MMA table showed about 0.45% (6/18) and top APYs about 3.5-3.9% (June 2026). The Bankrate page was internally inconsistent (header dated 2026-10-27 with 0.47% but table ending 6/18), so no precise current average was quoted. The monitorbankrates page for 10-22 did not load. A 2009 depositaccounts.com article still describes the old six-per-month rule as current, so it was NOT used.
- Gap: NCUA's own page was not fetched this session; the post's "$250,000" for credit unions rests on general knowledge and the existing high-yield savings post, not a fresh NCUA source. The post tells readers to check their account's own transfer-limit terms. Next pending keyword: dynamic currency conversion (travel-finance), index 64.

## 2026-10-26 (end of session) — Index of what was done 2026-10-24 to 10-26, plus working notes for the next session

### Posts published (all pushed straight to main, Deploy + Close post reminder green)
- 10-24 ETFs vs. Mutual Funds (d53adb1, keyword 60); 10-25 Multi-Currency Wallets Compared (e56ca17, keyword 61); 10-26 How to Read Crypto News Without Getting Burned (d294322, keyword 62). Next pending keyword: money market accounts explained (saving), then dynamic currency conversion (travel-finance). Queue after today: 62 published, 29 pending before the 10-26 post, so 28 pending now. Site: 65 posts, 78 built pages (pages = posts plus home, pillar and other static pages; the build count is a health check, not the article count).

### Other changes
- Analytics: 2026-10-26 GoatCounter cumulative snapshot saved (301c907); skip-own-visits already set (Ignore IPs); Bing Webmaster Tools set up by import from Google Search Console and sitemap submitted, status Success with 78 URLs (Google sitemap already Success since 08-18).
- Stale-item refresh (aa16c01): Eurozone HICP post to September data (3.8%), UPI post corrected for NPCI's 10-13 deferral of the merchant fee, credit wording softened, credit/news-trends pin accent contrast fixed (see the entry below this one for detail).

### Open items (not done)
- Fed post refresh after the Oct 27-28 FOMC; owner's decision on merging the two Fed posts; EPRA refresh mid-November; UPI recheck (post-Diwali date, Supreme Court follow-up, NPCI cap review by 12-31); Search Console indexing check for the newest posts; optional IndexNow for Bing; "under 10% stops dragging the score" claim in what-hurts-your-credit-score unverified; two hand-edited-looking pin/hero sets (what-inflation-reports-mean-for-your-budget, what-stock-market-volatility-means-for-your-savings) still use the old dim accent; the Eurozone X draft in x-drafts.md still quotes 3.2%/14.3%.

### Working notes for next session
- The clone in the cloud workspace was /root/MoneyMattersDaily; write files there, not under /home/claude. The owner supplies a fresh PAT each session. Pushing needed the repo attached to the session with push access (add_repo with access push); before that the git proxy refused with 403. `gh` GraphQL is blocked, use the REST API. GitHub API access works only for repos attached to the session; only MoneyMattersDaily was attached, and it has no open issues or PRs.
- The owner's account lists these other repos (not attached, open tasks unchecked): teredatrades-news-scraper, Bejirond, GetGuaz, Amanstravels, kimudev, teredatrades-website, tallybook-app, Premarket-analysis-postmarket-journal-tool, teredatrades-market-data, teredatrades-calendar-extractor-backend, LTX-2 (fork).
- Fetch limits seen: revolut.com and its en-GB help page, investor.gov crypto custody alert, moneylife.in and the live moneymattersdaily.money pages were not fetchable in some sessions; use search-result URLs or note the gap in the post's sourcing.
- Commit messages and PR bodies end with the session attribution lines supplied in the session.

## 2026-10-26 (later) — Stale-item cleanup: Eurozone refresh, UPI correction, credit wording, pin contrast

Owner asked to work through the open items from the NOTES follow-up lists. Done today:

- **Eurozone HICP post refreshed** (closes the 2026-09-29 TODO). Now September 2026 data from Eurostat's 16 Oct release ("Annual inflation up to 3.8% in the euro area"): headline 3.8% (flash 2 Oct also 3.8%, so no revision), energy 18.9% (contribution 1.71 pp), services 3.2% (1.52), non-energy industrial goods 1.1% (0.29), food/alcohol/tobacco 1.3% (0.25), core 2.5%, monthly 0.6%. Rewrote the intro, components table, base-effect paragraph (energy was -0.4% a year ago, +4.0% on the month), headline-vs-core section, country paragraph (euro-area lowest Malta 2.4%, highest Lithuania 6.1% then Bulgaria 5.6%; DE 3.3, FR 3.4, IT 4.2, ES 5.0; a note not to read Romania 6.5%/Sweden 1.0% as euro-area rows), the worked example (recomputed in code: +EUR120.45 = about 4.3%; with a fixed energy contract +EUR54.30 = about 1.9%), next-release dates (flash 4 Nov, full 18 Nov), footer and pin rows. `updatedDate: 2026-10-26` set; pin regenerated and viewed. The figures were read from a third-party copy of the Eurostat release (poder360 PDF) and cross-checked against eunews (headline, contributions, top/bottom countries); eurostat's own site was not fetched. The existing X draft for this post still quotes the old 3.2%/14.3% (already-posted copy, left as is).
- **UPI post corrected.** It said the merchant fee takes effect 15 Oct. On 2026-10-13 NPCI deferred it ("keeping in mind the festive season") to "immediately post Diwali" on a date to be notified; no date was announced (Business Standard and PTI via ThePrint, both 10-13). Fee structure reportedly unchanged (0.4% above Rs 2,000, capped at Rs 300; Rs 5 flat for some categories). Supreme Court on 2026-09-28 refused a stay and asked the Centre, RBI and NPCI to respond within four weeks (Inc42). Post text, heading, description and footer now say deferred; `updatedDate` set. Still to re-check: whether a post-Diwali date is announced, the Supreme Court follow-up, and the NPCI 30% cap review by 2026-12-31. The Moneylife page for the deferral did not load; NOT verified which Diwali date applies, so the post gives none.
- **Credit wording.** credit-utilization-explained description no longer says utilization "is 30% of your FICO score" (now: sits inside the amounts-owed part, 30%). what-hurts-your-credit-score: row relabelled "Amounts owed (includes utilization)", the "65%" sentence reworded to match, and the unverified "60-110 points" late-payment figure replaced by a general statement (a search for a primary FICO source did not surface one). Still unverified in that post: "under 10% is where it stops dragging the score at all". `updatedDate` set on both.
- **Pin contrast.** `credit` and `news-trends` accents changed from midTeal (about 2.6:1 on the background) to lightTeal (about 5.6:1) in scripts/lib/visual-kit.mjs. Regenerated pins and heroes for the 14 posts in those two pillars and viewed two. Two posts' images regenerated differently even with the OLD palette, so they look hand-edited or older and were left untouched: what-inflation-reports-mean-for-your-budget and what-stock-market-volatility-means-for-your-savings (both still use the dim accent).
- Not done (not yet due or owner's call): Fed post refresh after the Oct 27-28 FOMC; merge/keep decision for the two Fed posts; EPRA refresh mid-November; Search Console indexing check; optional IndexNow.

## 2026-10-26 (later) — Bing Webmaster Tools set up; sitemap submitted

- Owner imported moneymattersdaily.money into Bing Webmaster Tools from Google Search Console (verification carried over; role Administrator). The import showed 0 sitemaps for this site, so the sitemap was submitted by hand: `https://moneymattersdaily.money/sitemap.xml`, last submit 2026-10-26, status "Processing", 0 errors, 0 warnings, 0 URLs discovered yet (normal at first).
- Google Search Console already had the same sitemap: submitted 2026-08-18, last read 2026-10-24, Success, 76 discovered pages (the sitemap now lists 78). The domain property is `sc-domain:moneymattersdaily.money`. Earlier "sitemap not submitted in GSC" suspicion was wrong; Bing's import list just showed 0.
- Confirmed later the same day (10-26): Bing status changed to Success, last crawl 2026-10-26, 78 URLs discovered, 0 errors/warnings, matching the 78-page sitemap. Nothing left to do for the sitemap on either engine.
- Follow-ups: check Search Console Pages for the newest posts.
- GoatCounter skip-own-visits is ALREADY DONE (checked 2026-10-26 in Settings: Ignore IPs = 196.188.230.167, set by the owner; exact-IP match only, so re-add if his IP changes; it is not known when it was saved, so earlier Ethiopia counts may include his own visits). Remove it from any follow-up list.

## 2026-10-26 (later) — GoatCounter cumulative snapshot saved

- Saved `content-pipeline/analytics/2026-10-26-traffic-summary.md` plus two screenshots (`2026-10-26-goatcounter-cumulative.png`, `...-cumulative-locations.png`). The browser tab strip and address bar were cropped off first (the tab strip showed an email subject); the cropped images were viewed before commit. The dashboard's "Sites:" bar and a truncated `contact@` link remain visible at the top of the first image.
- Headline: 205 visits 2026-08-15 to 10-26 (128 on 10-17). One 56-visit burst across several pages probably a crawler or single visitor, so the recent rate is somewhere between 2 and 8.6 a day. US 44%, Ethiopia 22%; Google 11, Bing 8, chatgpt.com 4, Pinterest 1.

## 2026-10-26 — How to Read Crypto News Without Getting Burned (news-trends)

- Published `how-to-read-crypto-news-without-getting-burned` (keyword index 62), `table` pin (Urgency / Guaranteed / One tip), hero, hand-shortened X draft. Pin viewed. Previous post 10-25 (multi-currency wallets); nothing skipped.
- Followed the crypto YMYL guidance: educational, no predictions, no coin picks, no exchange recommendations; "FooCoin" in the worked example is invented.
- Sources (2026-10-26, fetched): CFTC "Beware Virtual Currency Pump-and-Dump Schemes" advisory (red flags, chat-group mechanics, advice; page shows NO date, noted in the footer), CFTC release 8936-24 dated 2024-07-30 (relationship confidence/"pig butchering", fund-recovery scams, money mules), Kelley Drye 2017-11-14 (SEC warning on undisclosed paid promotion, quote on "nature, source, and amount of compensation"), Motley Fool 2023-03-24 (SEC charged eight celebrities; six settled for $400,000 without admitting or denying; the page did not name the rule cited). Reused GENIUS Act timing from the 10-25 post (MoFo summary + Motley Fool 2026-09-02 delay headline). SEC press release 2023-59 and the SEC 2017 statement were NOT fetched, so SEC facts are attributed to the secondary sources.
- FTC crypto scam page and Investor.gov alerts did not surface in search/fetch, so they are not cited. No current loss statistics used.
- Reverse links added in: what-is-cryptocurrency, gift-cards-and-your-budget, what-stock-market-volatility-means-for-your-savings, best-multi-currency-wallets-compared.
- Time-sensitive: GENIUS Act timing sentence; regulator tools/phone numbers not quoted (only "CFTC lists a complaint line").
- Next pending: money market accounts explained: how they differ from savings accounts (saving).

## 2026-10-25 — Multi-Currency Wallets Compared (app-comparisons)

- Published `best-multi-currency-wallets-compared-one-account-for-several-currencies` (keyword index 61), `table` pin (Fiat account / Stablecoin / Always), hero, hand-shortened X draft. Pin viewed before commit. No post went out 2026-10-22 or 10-23 earlier (see 10-24 entry); 10-24 post was ETFs vs mutual funds.
- Followed the 10-11 writer reminder: three families (fiat multi-currency accounts, local/regional wallets, stablecoin/crypto), compared on criteria with no single "best".
- Sources (2026-10-25, fetched): Wise US borderless page (40 hold/convert currencies, 20 receiving, card at mid-market, "not an FDIC-insured bank", balance protection NOT stated; no fee schedule), Payoneer multi-currency page (10 currencies listed, USD receiving 0-1%, free in US/UK/India/Japan/S Korea/Thailand, no conversion fee amount, fund protection and licensing NOT stated), Revolut help page en-DE (weekend 1%/0.5%/none by plan, fair-usage 0.5% over EUR 1,000 on Standard, 200 exchanges per 24h incl crypto; no markup info). Revolut en-GB help page and revolut.com did not load, so the post says the UK terms may differ. MoFo GENIUS Act alert (reserves, redemption, monthly reserve disclosure, no interest, not a deposit, effective earlier of 18 months after enactment or 120 days after final regs, earliest likely Q1 2027) and a Motley Fool headline dated 2026-09-02 (deadlines missed, rules delayed; body did not load).
- Not verified/left out: Skrill, Neteller, Remitly, telebirr, GCash, PIX details; any Wise/Revolut exchange-rate markup; Wise safeguarding specifics; Investor.gov crypto custody page (not on the fetch allowlist). The stablecoin section is deliberately general and points to the existing crypto post. The GENIUS Act enactment date was inferred from 2025 sources, not fetched, so the post says "the 2025 law".
- Worked example (1,000 paid; 3% / 1% / 0.5% margins; 1% weekend fee; 12 invoices) is made up, labelled, and checked in code.
- Reverse links added in: best-banking-apps-for-digital-nomads, multi-currency-budgeting-for-remote-workers, digital-wallets-compared, how-to-use-atms-abroad, what-is-cryptocurrency. Forward links to queued crypto-storage / stablecoins posts not added (not published).
- Time-sensitive: Revolut fee tiers, Payoneer fee/currency lists, Wise currency counts, GENIUS Act timing. Refresh after final stablecoin regulations land.
- Next pending: how to read crypto news without getting burned (news-trends).

## 2026-10-24 — ETFs vs. Mutual Funds: What's the Difference? (investing-basics)

- Published `etfs-vs-mutual-funds-whats-the-difference-and-which-fits-you` (keyword index 60), `table` pin (Mutual fund / ETF / Both), hero, X draft hand-shortened (script output was ~275 chars). Pin and hero viewed, nothing clipped. No post went out 2026-10-22 or 10-23 (skipped, not back-filled). Last publish before this was 10-21.
- Sources (2026-10-24, all fetched): SEC/Investor.gov "Characteristics of Mutual Funds and Exchange-Traded Funds" (NAV once a day vs market price, ETFs typically fewer capital gains distributions due to in-kind exchanges, no tax difference inside 401(k)/IRA, both can be active or passive), SEC "Updated Investor Bulletin: ETFs" 2023-02-23 (bid-ask spread as a hidden cost, premium/discount, tighter spreads for more liquid ETFs), SEC glossary entry for ETF, and FINRA "ETF vs. Mutual Fund" (annual expense ratios on both, mutual funds may add other fees, ETF commissions, investor controls when gains are realised).
- Deliberately NOT stated: any current expense ratios, fund minimums, or "all brokers are commission-free". The post says some brokers charge commissions and some don't (best-free-investing-apps-compared says the big US brokers charge $0 on ETFs). Leveraged/inverse ETFs are only flagged as risky with a pointer to the SEC's separate bulletin; that bulletin was not fetched. Part-share/fractional buying is mentioned as "check your broker", not asserted.
- Worked example (cost for $200/month, $5 commission, 0.05% vs 0.75% expense ratio on $10,000, $59.95/$60.00 quote) uses made-up figures, labelled as such and checked in code.
- US-rules framing with a closing pointer to the NISA, UK ISA and TFSA/RRSP posts for other countries.
- Reverse links added in: index-funds-explained-for-beginners, best-free-investing-apps-compared, stock-market-indices-explained (inline). The post links out to those plus compound-interest-explained-simply, how-to-start-investing-with-little-money, what-stock-market-volatility-means-for-your-savings and the three account posts.
- Process note: the clone lived at /root/MoneyMattersDaily while the first Write call went to /home/claude/..., so the post file had to be moved into the repo before hero/pin generation. Use the clone's absolute path.
- Time-sensitive: little. No numbers quoted as current; revisit only if SEC/FINRA guidance changes.
- Next pending: best multi-currency wallets compared (app-comparisons). The 2026-10-11 standing direction applies: go beyond mainstream apps and cover lesser-known options, including fiat and non-fiat (crypto/stablecoin) currencies, with the YMYL crypto guidance.

## 2026-10-21 — Is the Cheaper Gas Station Worth the Detour? (saving)

- Published `is-the-cheaper-gas-station-worth-the-detour` (keyword index 59), `table` pin (You save / It costs / Also count), hero, hand-edited X draft. Pin viewed, nothing clipped. No post went out 2026-10-18, 19 or 20 (skipped, not back-filled). Last publish before this was 10-17.
- Followed the 10-17 writer brief: hook is "aren't prices the same everywhere in a country?", then why prices differ, a six-row country table, break-even math with a made-up worked example (3 cases, run in code), what the posted price hides, a "government sets one price" section, mistakes, getting started. No app links, no commercial price apps named.
- Sources (2026-10-21), re-verified instead of reusing the brief: EIA "Regional gasoline price differences" (2025 PADD averages $2.68 Gulf Coast to $4.09 West Coast; taxes, distance from supply, disruptions, competition, environmental programs) and EIA "Factors affecting gasoline prices" (station-level reasons: operating costs, traffic, supply sources, competitors, marketing strategy); neither page shows an update date. ZDF heute 2026-04-09 (noon rule since 1 April 2026, E5 roughly 5-10 c/l dearer around midday, ADAC says more predictable but not cheaper). Consumer Protection WA FuelWatch page (updated 2026-06-29: 2pm notification, 24h lock from 6am, published by 2:30pm, cash prices excluding discounts and card fees). Régie de l'énergie press release 2026-04-01 (official map, obligation under s.67.1 of the petroleum products act, continuous updates). Kenya: tech-ish and The Kenya Times, both 2026-10-14 (EPRA cycle 15 Oct-14 Nov, super petrol Nairobi 226.96, Mombasa 223.81 KSh/L; end of the subsidy, no stabilisation, landed cost up 11.81%). Ethiopia: kept descriptive only (steps set by government, 2026 hikes tied to subsidy cost and supply disruption per birrmetrics 2026-05-04), no price quoted as current.
- Brief items NOT carried into the post: the 10-17 brief said Quebec launched 2026-04-15 with 2,000+ stations, 5-minute updates and $1,000-4,000 fines; the Régie's own release says 1 April and gives none of those, so only the release's facts are used. Dropped as unverified or stale: Austria's rule (status unknown), ZEW margin study, India state VAT, the US federal/state tax-per-gallon figures, Kenya's 2025 town prices (superseded by the October review). Ethiopian black-market point rests on 2025 headlines only (allAfrica, seen in search results, not fetched), so it is worded generally.
- Worked-example amounts (gap 0.06 and 0.02, 40/30/20 litres, 8 L/100km, price 1.74, 12/hour time value) are made up and labelled.
- Reverse links added in: how-to-save-money-on-a-low-income, how-to-make-a-budget-for-beginners, what-inflation-reports-mean-for-your-budget. The post links out to those two plus the two travel posts.
- Time-sensitive: every country row (German noon rule and its effects, FuelWatch times, Quebec map, EPRA's cycle ends 2026-11-14, Ethiopia's steps). Refresh after EPRA's mid-November review.
- Next pending: ETFs vs mutual funds: what's the difference and which fits you (investing-basics).

## 2026-10-17 (evening) — GoatCounter weekly snapshot saved; Bing follow-up

- Saved `content-pipeline/analytics/2026-10-17-traffic-summary.md` plus two screenshots (`2026-10-17-goatcounter-traffic.png`, `...-locations.png`). The browser tab strip and address bar were cropped off first because the repo is public and a tab title showed an unrelated email subject. Earlier snapshots in that folder were not re-checked for the same issue.
- This snapshot is a 7-day window (2026-10-10 to 10-17), not cumulative like the 08-31 to 09-21 ones. Headline: 19 visits, zero from Ethiopia, spread across nine pages, Bing out-referred Google (3 vs 1), no Pinterest referral, none of the 10-13 to 10-17 posts visited yet. 6 of the 8 visits to the digital-wallets post were one burst with no referrer.
- Also saved the cumulative view (2026-08-15 to 10-17: 128 visits, about 2.0/day; home page share down from 61% to 42%; first t.co/X referral) as `2026-10-17-goatcounter-cumulative.png`, summarised in the same file. Locations/browsers/sizes were not captured for the cumulative view.
- Follow-ups listed in the summary: submit `https://moneymattersdaily.money/sitemap.xml` to Bing Webmaster Tools (owner asked how; not confirmed done), check Google Search Console indexing for the five newest posts, consider GoatCounter's skip-own-visits setting.

## 2026-10-17 (later) — New queued post + writer brief: "is the cheaper gas station worth the detour" (saving)

### What was done
- Added keyword "is the cheaper gas station worth the detour? how to work it out, and how fuel pricing differs by country" (pillar `saving`) as the NEXT pending item, ahead of "ETFs vs mutual funds" (move it down if preferred). Queue is now 91 entries, schema unchanged.
- Origin: an unsolicited outreach email (2026-10-12) from a developer of a fuel-price app asked for a mention and link. Owner chose not to feature it. The topic was kept as an independent article. **Do not link to that app or any commercial price app**; official public tools (WA FuelWatch, Regie essence Quebec, Germany's MTS-K transparency data) are fine to name.
- Owner's own starting assumption was that pump prices are identical within a country, which is a common one and a good opening hook. He asked to explore how this differs by country.

### Research already done (2026-10-17, re-verify on the day of writing)
- **US (EIA):** regional gaps are real. 2025 annual regular-grade averages by region ran from about $2.68/gal (Gulf Coast) to $4.09 (West Coast). EIA's stated reasons for differences: state/local taxes, distance from supply, supply disruptions, retail competition, environmental fuel programs. EIA also says even nearby stations can price differently because of traffic, rent, supply sources, ownership (refiner-owned vs independent) and operating costs. Retail price split (2025): crude about 51%, taxes about 17%, distribution and marketing about 18%, refining about 14% (EIA chart, mapping inferred from layout). Federal gas tax 18.40 c/gal; state taxes/fees averaged 33.55 c/gal as of Jan 2026.
- **Germany:** the "12 o'clock rule" (KPAnG, in force 2026-04-01) lets stations raise prices only once a day, at noon; cuts unrestricted. ZEW early evidence (28-day window, about 15,000 stations from the MTS-K): gasoline margins up about 5-6 c/l, diesel no significant effect, "increased price transparency but failed to reduce price levels"; margins lower from about 4am to noon, higher after noon. Practical tip for readers: before-noon fill-ups.
- **Austria:** a March 2026 report (bluewin, 2026-03-16) says increases were limited to once a day for about 15 years, then to Mon/Wed/Fri at noon, described as limited to one month and criticised by the ÖAMTC. Status after that is UNVERIFIED; check before quoting.
- **Western Australia (FuelWatch):** retailers must notify next-day prices by 2pm; prices are locked for 24 hours from 6am the next day; tomorrow's prices are published by 2:30pm; listed prices are standard cash prices (no supermarket-docket discounts).
- **Quebec:** Regie essence Quebec (the province's energy board map) launched 2026-04-15 with real-time prices at over 2,000 stations; retailers must update within five minutes; fines $1,000-$4,000 for first offences. A 2024 government-commissioned study (economist Robert Clark) found prices notably higher in Quebec City, the Gaspesie and the Cote-Nord.
- **India:** the central excise is uniform nationwide but state VAT/levies differ, which a May 2026 government note calls the biggest reason for variation between states (e.g. Andhra Pradesh about 31% VAT plus extras; several states at or below Rs 102/litre for petrol). Oil marketing companies revise prices; there were increases on May 15, 19 and 23, 2026. Source is a government note defending policy, so attribute it.
- **Kenya (EPRA):** maximum pump prices set monthly, differ by town. Review 2025-06-15 to 07-14: Super Petrol Nairobi 177.32, Mombasa 174.01 (lowest), Kisumu 177.28, Nakuru 176.47, Eldoret 177.28 KSh/L, incl. 16% VAT. A good example of a regulated market that still has town-level differences (reason for the town gaps not stated in the source, so don't assert one).
- **Ethiopia (owner's home market):** prices are government-set by the Ministry of Trade and Regional Integration and change in steps, not station by station. 2025-2026 steps seen in reports: petrol 98.98 birr/l (Jan 2025), 132.18 (2026-03-10), 142.41 (2026-04-01), 167.50 (reported 2026-05-04, in a "latest price schedule circulated to fuel retailers"). The government says it subsidises part of the gap and that the 2026 hikes followed the Hormuz closure and supply disruption. Reports in 2025 gave official prices specifically for Addis Ababa and described shortages with black-market prices that varied by location (about 225 birr/l in Amhara cities, about 300 in Afar, versus an official 101 for gasoil in March 2025). UNVERIFIED: whether official prices differ slightly by town (the ministry's older statements could not be fetched, robots-blocked). Do not quote any Ethiopian price as "current"; say they are announced by the ministry and change often.

### Suggested structure for the post
1. Hook: "Aren't gas prices the same everywhere in a country?" Sometimes yes (government-set), often no.
2. Why prices differ within a country (taxes, distance from supply, competition, ownership, time of day) with the EIA points above.
3. How other countries handle it (short country table: who sets the price, how often it changes, what drivers can check), with "as of" dates and hedges.
4. The break-even math, currency- and unit-neutral: savings = (price gap per litre) x (litres bought); detour cost = (extra km) x (litres per km) x (price). Worked example with made-up numbers, then a rule of thumb. Include time value, wear, safety, and discounts (loyalty cards, card fees, premium vs regular).
5. If your country sets one price (e.g. government-set), the saving is in other places: fill-up timing, avoiding black-market fuel, driving habits, not detouring for a small gap.
6. Mistakes, getting started.
- Pin: a `table` pin or `flow`; keep title around 50 characters. Keep claims dated and sourced; no app links.
- Time-sensitive: every country item above (Germany rule, Austria rule, Ethiopian steps, Kenyan caps, India VAT).

## 2026-10-17 — What Makes Up a Credit Score (and What Doesn't) (credit)

- Published `what-makes-up-a-credit-score-and-what-doesnt` (keyword index 58), `table` pin (Payment history 35% / Amounts owed 30% / Income Not in it). Title shortened from the keyword for the pin (3 lines). Pin viewed, nothing clipped. X draft hand-edited.
- Overlap decision: `what-hurts-your-credit-score` (2026-08-23) already has the 35/30/15/10/10 table. This post is positioned as the broader explainer: what a score is (FTC), the five FICO categories with FICO's own caveats, VantageScore's influence labels (no numbers), the full FICO "what's not in your score" list, why lenders still see income, score bands, and what to do. Both now cross-link.
- Sources (2026-10-17), primary: FICO "what's in your credit score" (page showed "Updated October 2026": 35/30/15/10/10, only inquiries from last 12 months count and stay on report two years, importance may vary by person, UltraFICO exception); FICO "what's not in your credit score" (undated: protected characteristics, age, income/employment, location, account interest rate, child support, consumer-initiated/promotional/administrative/employer inquiries, non-bankruptcy public records, credit counseling); FICO "what is a FICO score" (300-850 bands, multiple versions); FTC "Credit Scores" (published 2023-11-07, modified 2026-05-05: 300-850, FICO most used by lenders, insurers and phone companies use scores, models differ, free reports weekly at AnnualCreditReport.com, free score offers may need a subscription); VantageScore consumer page (influence labels only, undated, may be 2023 content).
- Not used / limits: VantageScore's knowledge-center URL errored (working URL found via search); the VantageScore page gave no numeric weights or score range, so none are claimed. FICO's pages don't mention debit cards or rent, so the post makes no claim about either. No UK/other-country scoring beyond a link to the existing UK post.
- Possible follow-up (not changed): `credit-utilization-explained` says (frontmatter description) that utilization "is 30% of your FICO score"; FICO's 30% category is "amounts owed", which covers total debt as well as how much available credit is used. The new post words it accurately; consider softening the older description. Also `what-hurts-your-credit-score` labels the 30% row "Amounts owed (utilization)" and gives a fixed "60-110 point" late-payment drop that this post doesn't repeat or verify.
- Pin legibility: the credit and news-trends pillar accents render dim on the teal background, so table values ("35%", "Not in it"), the pillar subtitle and the footer URL are low contrast. Existing palette (scripts/lib/visual-kit.mjs), not changed; worth reviewing if pins are meant to be read on a phone.
- Reverse links added in: what-hurts-your-credit-score, credit-utilization-explained, does-checking-your-own-credit-score-hurt-it, how-to-build-credit-from-scratch. (An earlier attempt to add one inside an italic footer was caught and redone before commit.)
- Time-sensitive: FICO weights/bands and the FTC page; low risk, re-check if FICO updates its education pages.
- Next pending: ETFs vs mutual funds: what's the difference and which fits you (investing-basics).

## 2026-10-16 — Gift Cards and Your Budget: Fees, Rules, and Scams (budgeting)

- Published `gift-cards-and-your-budget-fees-rules-and-scams` (keyword index 57), `table` pin (Treat it as/Fees/Asked to pay). Title shortened from the keyword for the pin (3 lines). Pin viewed, clean. X draft hand-edited.
- Framed as US-rules post with an explicit "other countries and some states differ" note. Sections: types of cards, what Regulation E says, fees that still exist (with a made-up worked example), using gift cards in a budget, the "gift cards are for gifts" scam rule (stories, warning signs, what to do if you paid), buying safely, mistakes.
- Sources (2026-10-16), primary: CFPB's presentation of 12 CFR 1005.20 (definitions, 5-year funds rule, inactivity fees only after one year of no activity and one per month, disclosures on the card, exclusions, applies to products sold on/after 2010-08-22); FTC "Avoiding and Reporting Gift Card Scams" (published 2026-01-28, modified 2026-06-09: why scammers use gift cards, stories, warning signs, what to do, Apple/Google can freeze a card); FTC holiday gift card tips (undated page: stickers, receipt, terms, auction sites); FTC Feb 2024 checkout alert; CFPB Dec 2012 blog (archived, so used only for store vs network-branded cards, lost-card handling and the closed-retailer caution, flagged as older).
- Not used: the first three fetches (FTC scams page, FTC gift cards page, CFPB ask page) errored on the original URLs; the working URLs came from search. FTC's 2021 data-spotlight loss figures were fetched but deliberately left out as stale. The "card rack tampering" idea came only from a 2019 reader comment on an FTC page, not FTC advice, so the post only repeats the FTC's check-stickers/PIN-not-exposed tip. No UK/EU/Canada rules were researched. The 10-11 writer reminder (multi-currency/crypto options) was considered; it doesn't fit gift cards much, so the only crypto link is a cross-link to the scam-pattern overlap.
- Worked-example amounts (50 card, 5 purchase fee, 2 monthly inactivity fee) are made up and labelled.
- Reverse links added in: how-to-build-a-sinking-fund-for-irregular-expenses, envelope-budgeting-method, how-to-make-a-budget-for-beginners, what-is-cryptocurrency-how-it-works-and-the-risks. Forward link to the queued holiday-budget post is NOT in (not published yet); add when it ships.
- Time-sensitive: scam guidance and Regulation E are stable but re-check the FTC page if it is revised; holiday timing makes this a good post to re-share in November.
- Next pending: what actually makes up a credit score (and what doesn't) (credit).

## 2026-10-15 — What the Fed Does and How It Affects Your Money (news-trends)

- Published `what-the-federal-reserve-does-and-how-rate-decisions-affect-your-money` (keyword index 56), `flow` pin (Fed sets rate / Banks adjust / Reaches you; labels kept under 14 chars). Title shortened from the keyword for the pin. Pin viewed, clean (news-trends accent text is dimmer than other pillars, existing palette, not changed). X draft hand-edited to fit 280.
- Overlap decision: the site already had `what-fed-rate-decisions-mean-for-you` (2026-08-19, short wallet-level piece, no depthReviewed). This post is positioned as the broader explainer (what the Fed is, mandate, tools, the Sept 2026 decision, transmission table, worked example) and links to the older post for the short version; both now cross-link. Not merged or rewritten. Possible follow-up: refresh the older post with current figures or fold it in, owner's call.
- Facts, all primary (federalreserve.gov, fetched 2026-10-15): FOMC statement 2026-09-16 (target range raised 1/4 point to 3-3/4 to 4 percent, 12-0 vote, "inflation remains elevated", "ample reserves"); Chair Warsh press conference 2026-09-16 (Aug total PCE about 3.6%, core PCE about 3.2%, unemployment about 4.1%, "removed a dose of accommodation"); H.15 for 2026-10-13 (effective fed funds 3.88%, prime 7.00%, 3-month Treasury 4.26%, 10-year 5.21%); FOMC calendar page updated 2026-10-07 (next meetings Oct 27-28, Dec 8-9); Fed "monetary policy goals and how it works" page (dual mandate, 2% PCE, tools, $3.7T asset purchases) and FOMC page (12 members, 8 meetings, Board handles discount rate and reserve requirements).
- Not used: the press conference mentioned CPI "about 2.4 percent", which doesn't obviously match the July BLS figures in the 09-06 inflation post, so the post uses PCE only and doesn't quote CPI. No mortgage-rate or credit-card APR figures were fetched, so none are quoted; the mortgage point is made with Treasury yields and hedged. SEP projections and dot plot deliberately left out (avoid forecasting). Fed's own openmarket.htm page hit a permission prompt and wasn't needed.
- Worked-example amounts (5,000 balance, 10,000 savings, quarter-point) are illustrative and labelled.
- Reverse links added in: what-fed-rate-decisions-mean-for-you, what-inflation-reports-mean-for-your-budget, how-european-central-bank-rate-decisions-affect-your-money, high-yield-savings-accounts-explained.
- Time-sensitive: refresh after the Oct 27-28 FOMC meeting (rate range, H.15 figures, the "next meetings" paragraph, and the 3.75-4% mention in the X draft).
- Next pending: gift cards and your budget: how they work, hidden fees, and scams to avoid (budgeting).

## 2026-10-14 — What Is Cryptocurrency? How It Works and the Risks (investing-basics)

- Published `what-is-cryptocurrency-how-it-works-and-the-risks` (keyword index 55), `table` pin (Insured/Reversible/Value). Title shortened from the keyword so the pin stays at 4 lines. Pin viewed, clean. X draft hand-edited.
- Framed per the YMYL writer guidance: educational only, risks as prominent as mechanics, no price predictions, no coin picks, no affiliate language. Includes a scam warning-sign list, custody, no reversal, taxes (US as one example, others told to check their own country), a short stablecoin/payments pointer, and a "if you're curious" section.
- Sources (2026-10-14), primary: FTC consumer advice "What to know about cryptocurrency and scams" (BCP staff, June 5, 2025: definition, not backed or insured by a government, payments generally irreversible, public blockchain, scam patterns and warning signs); SEC Investor.gov crypto assets spotlight (definition, wallets store keys not assets, Form D is not SEC approval, false registration claims); IRS digital assets page (property not currency, reporting, 1099-DA from Jan 1 2025, page updated Sep 2 2026); bitcoin.org "how it works" (ledger, keys, 10-60 min first confirmation, mining).
- Not verified: FDIC page failed to load, CFPB page returned the wrong article, and Investor.gov's glossary page was empty. The no-deposit-insurance point rests on the FTC's "not backed or insured by a government" wording and is hedged ("generally"). No market figures, supply caps or prices are quoted.
- Reverse links added in: index-funds-explained-for-beginners, stock-market-indices-explained-sp-500-dow-jones-and-nasdaq, best-free-investing-apps-compared. Forward links to the queued crypto-storage, bitcoin-vs-ethereum-vs-stablecoins and multi-currency wallets posts are NOT in yet; add them when those publish.
- Time-sensitive: US tax details (1099-DA, form questions) and the regulatory picture; refresh when the IRS/SEC pages change.
- Next pending: what the Federal Reserve does and how its rate decisions affect your money (news-trends).

## 2026-10-13 — How to Use ATMs Abroad Without Overpaying in Fees (travel-finance)

- Published `how-to-use-atms-abroad-without-overpaying-in-fees` (keyword index 54), `table` pin (Machine fee/Bank fees/Conversion). Pin viewed, nothing clipped. X draft hand-edited.
- Structure: three costs (operator fee, bank fees, exchange rate), decline DCC / pay local, fewer larger withdrawals, choosing machines, checking your own bank first, which card for cash (credit card cash advances flagged), mention of agent/QR systems in Africa/China, common mistakes.
- Sources (2026-10-13): Wise "Using ATMs abroad" (updated July 2024: operator surcharge, 1-3% bank conversion, DCC advice, HSBC 2.75% example not used in post); Wise Euronet guide (fee often around EUR 4, markup up to 13%, a competitor's claim, hedged in post); NerdWallet debit-card foreign transaction fees (1-3%, ATM fees up to about $5 plus percentage, premium accounts up to $35/month). Did not fetch any bank's or Visa/Mastercard's own pages, and the first-party searches (CFPB, networks) returned no usable pages. Worked-example markups (5-10%) are labelled illustrative, not sourced.
- Wise and Revolut are named only as examples of multi-currency cards, with no fee figures and a read-current-terms caveat. Per the 10-11 writer reminder, a fuller multi-currency/crypto comparison is left to the queued multi-currency wallets post.
- Reverse links added in: how-to-manage-money-while-traveling-abroad, best-banking-apps-for-digital-nomads, multi-currency-budgeting-for-remote-workers.
- Time-sensitive: fee ranges and provider terms; refresh against a bank's or card network's own pages when they can be fetched.
- Next pending: what is cryptocurrency: a beginner's guide to how it works and the risks (investing-basics).

## 2026-10-12 — How to Build a Sinking Fund for Irregular Expenses (saving)

- Published `how-to-build-a-sinking-fund-for-irregular-expenses`, `table` pin (Emergency/Sinking fund/Monthly). Pin checked, nothing clipped. X draft hand-edited.
- Sources: none used. Amounts are illustrative and currency-neutral; no rates or legal claims.
- Reverse links added in: how-much-emergency-fund, how-to-budget-on-an-irregular-income, best-ways-to-automate-your-savings, envelope-budgeting-method.
- Next pending: how to use ATMs abroad without overpaying in fees (travel-finance).

## 2026-10-11 (later) — Writer reminder: go beyond the mainstream payment apps (owner request)

### Reminder for future articles
When an article touches payment apps, wallets, cards or money transfer, do not
stop at the mainstream names (Apple Pay, Google Pay/Wallet, PayPal, Venmo, Cash
App, Zelle). Also cover lesser-known options, and specifically apps that work
with **different currencies, both fiat and non-fiat (crypto/stablecoins)**. The
10-11 digital wallets post covers only the big three; the owner wants later
posts to widen the field.

### Queued posts this applies to
- best multi-currency wallets compared: one account for several currencies
- best peer-to-peer payment apps compared: Venmo, Cash App, Zelle, and PayPal
- best international money transfer services compared
- best prepaid cards compared / prepaid travel cards vs travel debit cards /
  prepaid vs debit vs credit cards
- how to compare crypto exchanges, how to store crypto safely, what is
  cryptocurrency (include crypto payment options where relevant)
- gift cards and your budget (digital/gift-card payment options)
- Also worth weaving into any future travel-finance, remittance or "managing
  money in <country>" post.

### What to include (candidates to research, not endorsements)
- **Multi-currency fiat accounts and transfer services:** e.g. Wise, Revolut,
  Payoneer, Skrill, Neteller, Remitly, WorldRemit. Compare on supported
  currencies, fees and exchange-rate margin, limits, who can open an account,
  and protections.
- **Regional and local wallets/rails:** e.g. M-Pesa, telebirr (Ethiopia, which
  matches the site's audience), UPI (India), PIX (Brazil), GCash (Philippines),
  Alipay and WeChat Pay (China). Several already have posts here; link to them.
- **Non-fiat (crypto and stablecoin) payment options:** wallet apps, exchange-based
  payment features, stablecoins (e.g. USDC, USDT) used for payments or transfers.
  Same YMYL bar as the crypto posts: risk-forward, no price predictions or
  picks, explain custody, volatility, scams, the on/off-ramp fees and that
  regulation and tax treatment vary by country.
- Bridge products that mix both (fiat accounts that also hold crypto, or
  crypto-funded cards): flag clearly which part is regulated and insured and
  which is not.

### Verification rules
- Availability, licensing, supported currencies and fees change often and differ
  by country: check each provider's own pages the day of writing and name the
  country. If a provider's fee or country page cannot be fetched (this has
  happened with PayPal and others), do not quote figures; describe fees
  qualitatively and say so in NOTES.
- A provider being on this list is not a recommendation. Compare on criteria,
  avoid a single "best", and note anything unavailable in the reader's country.
- Consider a follow-up post, "digital wallets beyond Apple Pay, Google Pay and
  PayPal", to cover what the 10-11 article left out (not queued yet).
---

## 2026-10-11 — Published today's post: "Digital Wallets Compared: Apple Pay vs Google Pay vs PayPal"

### What was done
Published the next pending keyword (app-comparisons). Framed as card holders
(Apple Pay, Google's wallet: store your existing cards) vs an account (PayPal:
its own balance/bank/card funding). Side-by-side table on devices, what it
holds, card protection, buyer protection, in-store, availability, and fees; a
section per wallet with who it fits (no single "best"); a worked example of
combining them; security habits; common mistakes. Explains Google's confusing
naming (Wallet app for tap-to-pay, "Google Pay" as the checkout option, and
standalone UPI app in India, linked to the UPI post).

Sources (2026-10-11), provider pages: Apple Support (devices; Face ID/Touch ID/
passcode; "not available in all markets") and Apple's Apple Pay security page
(device account number kept in the Secure Element, merchant never gets the real
card number, Apple does not store the original card numbers); Google Wallet
help (tap to pay needs a supported country, card and NFC; a virtual card is
created for eligible cards; rooted or uncertified phones can fail setup);
PayPal's "how PayPal works" page (stores payment methods, funding from balance
/bank/cards, Purchase Protection on eligible purchases, PayPal Debit Card
in stores, fintech not a bank, FDIC only for certain USD balances, services
vary by country).

Not verified: PayPal's fee tables (fee page blocked by a security check; the
help page didn't contain them) and Google's Pay-vs-Wallet explainer (page
error). The post therefore gives NO fee figures, says fees "depend on what you
do and where you are", and points to PayPal's fee page. Apple/Google/PayPal
supported-country lists were not fetched, so availability is described
generally.

Reverse links added to best-money-management-apps-for-upi-and-digital-payments-in-india,
managing-money-in-china-alipay-wechat-pay-and-digital-banking-basics and
how-to-manage-money-while-traveling-abroad (new line before the footer); links
out to the UPI, China, Africa mobile money and travel posts. Hero + pin
(`table` pinVisual) via standard scripts; pin viewed, clean. X draft
hand-edited. Keyword marked `published`.

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/digital-wallets-compared-apple-pay-vs-google-pay-vs-paypal.png`.
- Time-sensitive: wallet availability, features and PayPal fees; refresh with
  PayPal's fee page and Apple/Google country lists when they can be fetched.
- Script issues still open: generate-x-drafts.mjs truncates mid-word; pin titles
  over 5 lines are clipped; flow labels over about 14 characters crowd the box.
- Next pending keyword: "how to build a sinking fund for irregular expenses"
  (saving).
---

## 2026-10-10 — Published today's post: "How to Budget as a Couple With Separate Finances"

### What was done
Published the next pending keyword (budgeting). Covers who it is and isn't for
(including a short safety note for controlling or coercive money situations),
agreeing what counts as shared, four split methods (equal, proportional to
income, by category, yours/mine/ours), a worked example (take-home 3,000 and
2,000, shared costs 2,500: equal split takes 41.7% vs 62.5% of take-home,
proportional takes 50% each), account setup with automatic transfers, shared
goals, a monthly check-in, debt/credit/legal basics, and common mistakes.

Sources: none fetched. Attempts at FDIC joint-account coverage and a CFPB
joint-account page returned an error and the wrong page, so the post makes no
deposit-insurance or legal specifics and words joint-account liability and
credit-file points as "generally" / "varies by bank and country". It is a
how-to based on common practice, so no time-sensitive figures need refreshing.

Pin: first flow labels "Set up accounts" and "Monthly check-in" ran edge to
edge and the arrow touched the third box (same bug as 10-06); changed to
"Open accounts" and "Review monthly". Rule of thumb: keep flow labels to about
14 characters or fewer.

Reverse links added to 50-30-20-budget-rule-explained,
zero-based-budgeting-explained and how-much-emergency-fund (new line before the
footer); links out to those plus best-ways-to-automate-your-savings,
best-budgeting-apps-compared and how-to-build-credit-from-scratch. Hero + pin
(`flow` pinVisual) via standard scripts; pin viewed after the label fix. X
draft hand-edited. Keyword marked `published`.

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/how-to-budget-as-a-couple-with-separate-finances.png`.
- Script issues still open: generate-x-drafts.mjs truncates mid-word; pin titles
  over 5 lines are clipped; flow labels over about 14 characters crowd the box.
- Next pending keyword: "digital wallets compared: Apple Pay vs Google Pay vs
  PayPal" (app-comparisons). Needs current fees/availability checked on each
  provider's own pages.
---

## 2026-10-09 — Published today's post: "Stock Market Indices Explained: S&P 500, Dow Jones, and Nasdaq"

### What was done
Published the first item of the reordered queue (investing-basics). Covers what
an index is (a list plus a weighting rule, not something you can buy), the
S&P 500 / Dow / Nasdaq Composite / Nasdaq-100, a worked two-stock example of
price weighting vs size weighting giving opposite headlines (+3.0% vs -2.1%),
what size weighting means (concentration, tech tilt), index funds/ETFs as the
way to invest, a short international note (FTSE 100, Nikkei 225, Nifty 50,
Sensex), how to read index numbers (percent not points, dividends usually
excluded from headline levels), and common mistakes.

Sources (2026-10-09): Wikipedia pages for the S&P 500, Dow Jones Industrial
Average, Nasdaq Composite and Nasdaq-100 (tertiary). Attempts at primary
sources (S&P Dow Jones Indices, SEC Investor.gov) timed out on a permission
prompt, Investopedia was blocked, and Bankrate errored, so the post sticks to
stable construction facts, says "roughly 500" / "30" / "thousands of
securities", and deliberately quotes no index levels, divisor values or market-cap
thresholds. A primary-source recheck (S&P DJI methodology pages) would tighten it.

Pin gotcha: pin titles are the post title wrapped at 18 chars and hard-capped
at 5 lines, so a long title is silently clipped (the first long title lost
"Measure"). Shortened the title to fit 4 lines; keep titles to about 60
characters, or add a `pinTitle` override to generate-pin.mjs later.

Reverse links added to index-funds-explained-for-beginners and
what-stock-market-volatility-means-for-your-savings; links out to those plus
how-to-start-investing-with-little-money. Hero + pin (`table` pinVisual) via
standard scripts; pin viewed, clean after the title fix. X draft hand-edited.
Keyword marked `published`.

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/stock-market-indices-explained-sp-500-dow-jones-and-nasdaq.png`.
- Script issues still open: generate-x-drafts.mjs truncates mid-word; pin
  titles over 5 lines are clipped.
- Next pending keyword: "how to budget as a couple with separate finances"
  (budgeting).
---

## 2026-10-08 (later) — Keyword queue reordered and refilled (8 → 40 pending)

### Why
Three credit posts in a row (dispute, secured cards, checking your score) after
five travel-finance in a row: the queue had been built in pillar-sized chunks and
posts were taken in file order. Only 8 pending keywords were left (about 8 days).

### What was done
- Reordered the 8 existing pending keywords and added 32 new ones across all
  seven pillars; queue is now 40 pending (~40 days). The 50 published entries
  are untouched. Order was checked by script: no pillar twice in a row, no theme
  (crypto, commodities, prepaid/cards, payments, gift cards) within 3 days of
  itself, and the next post is not credit.
- New topics requested by the owner: crypto (what it is, bitcoin vs ethereum vs
  stablecoins, storing it safely, reading crypto news, comparing exchanges),
  NFTs, commodities (how to invest, gold, oil/commodity price swings), stock
  market indices, ETFs vs mutual funds, dollar-cost averaging, multi-currency
  wallets, digital wallets (Apple/Google Pay/PayPal), P2P payment apps, prepaid
  cards, gift cards, travel cards (travel credit cards, prepaid travel vs travel
  debit), international money transfers, ATMs abroad, dynamic currency
  conversion, travel insurance, BNPL, prepaid vs debit vs credit, Fed rate
  decisions, tariffs, falling currencies, savings in high-inflation countries,
  money market accounts, holiday/gift budgeting, subscriptions.
- Schema unchanged (`keyword`, `pillar`, `status` only), so daily-post-reminder
  keeps working: it takes the first pending item in file order.

### Writer guidance for the sensitive topics (YMYL)
- Crypto, NFTs, commodities, indices and exchanges: educational only. No price
  predictions, no "buy this" picks, no affiliate-style hype. Lead with risks
  (volatility, scams, custody, no deposit insurance, tax treatment varies) and
  say plainly that these can lose most or all of their value.
- Regulation, tax and ETF/product facts are time-sensitive and vary by country:
  verify against primary sources (regulator or official pages) the day of
  writing, name the jurisdiction, and hedge anything secondary-sourced, same bar
  as the CPI and ISA posts. Primary-source page fetches sometimes time out on a
  permission prompt; retry or note the limitation in NOTES rather than guessing.
- Comparison posts (wallets, prepaid cards, P2P apps, transfer services, crypto
  exchanges): compare on criteria (fees, limits, availability, protections),
  verify current fees from each provider's own page, and avoid declaring a
  single "best".
- Keep country-specific claims scoped to the country named; the site's audience
  is increasingly non-US.

### Still open
- Index numbers in older entries ("next pending keyword: index N") refer to the
  old file layout. Pending items now start at index 50 with the stock-market
  indices post; use the first pending item, not an index.
---

## 2026-10-08 — Published today's post: "Does Checking Your Own Credit Score Hurt It? Soft vs. Hard Inquiries Explained"

### What was done
Published the next pending keyword (index 49, credit pillar). Covers the short
answer (own checks are soft inquiries, zero effect), what counts as soft vs.
hard, the typical hard-inquiry cost and how long it counts vs. how long it
stays on the report, why bursts of applications cost more, the single-loan
rate-shopping exception (do it inside 14 days to be safe), prequalification
vs. applying, the credit-limit-increase gray area, a worked example, and
common mistakes (including an unrecognized hard inquiry as a possible
identity-theft sign, linked to the dispute post).

Sources (2026-10-08): Bankrate hard vs. soft pull page (quotes FICO: for most
people one inquiry costs fewer than five points; up to two years on the report;
FICO counts the past 12 months), Finder (own checks are soft; roughly 5-10
points per inquiry, a looser range), SuperMoney (rate-shopping windows: newer
FICO 45 days, older FICO and VantageScore 14 days; cards/personal loans not
bundled). Fetches of MyFICO, CFPB, FTC and Experian timed out waiting on a
permission prompt (not a site failure), so no claims rest on those; the point
cost is given as a range and the windows as "about". The existing
what-hurts-your-credit-score post already covers the same ground briefly and
is consistent with this one.

Reverse links added to what-hurts-your-credit-score, how-to-build-credit-from-scratch
and secured-credit-cards-explained. Hero + pin (`table` pinVisual) via standard
scripts; pin viewed, clean. X draft hand-edited (script truncates mid-word).
Keyword marked `published`.

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/does-checking-your-own-credit-score-hurt-it.png`.
- Time-sensitive: scoring-model rate-shopping windows and point impacts; a
  primary-source recheck (MyFICO/CFPB) would tighten the hedged ranges.
- Script issue still open: generate-x-drafts.mjs truncates long descriptions
  mid-word.
- credit-utilization-explained says a limit-increase request "usually" triggers
  a soft inquiry while its mistakes section implies a hard one can occur; the
  new post calls it issuer-dependent. Worth aligning that wording later.
- Next pending keyword: index 50, "what actually makes up a credit score (and
  what doesn't)".
---

## 2026-10-07 — Published today's post: "Secured Credit Cards Explained: How They Work and When to Graduate Off One"

### What was done
Published the next pending keyword (index 48, credit pillar). Covers how the
deposit sets the limit (deposit is not a payment), what to look for (reports
to all three bureaus, low/no annual fee, graduation path, refundable deposit),
a use-it strategy (one small bill, autopay in full, low utilization), when and
how to graduate (convert vs apply elsewhere), whether to close the card
afterward, a worked example ($300 deposit, $30 bill, about 10% utilization),
and common mistakes.

Sources (2026-10-07): TD's secured-to-unsecured guide (6 to 12 months typical,
some issuers auto-review after about 6 months, deposit returned as statement
credit on conversion, only after closing if switching issuers, fair-range
score around 580-669 as a common lender preference) and Experian's secured
card explainer (deposit minimum often from $200, all-three-bureau reporting,
annual fees from none up to roughly $35-$49). Two CFPB URLs tried for the
basics returned the wrong page (mortgage insurance) or a 404, so no CFPB
claims are made; all figures are hedged as varying by issuer.

Reverse links added to how-to-build-credit-from-scratch and
credit-utilization-explained; links out to those two plus
what-hurts-your-credit-score and how-to-dispute-an-error-on-your-credit-report.
Hero + pin (`table` pinVisual) via standard scripts; pin viewed, clean. X draft
hand-edited (script truncates mid-word). Keyword marked `published`.

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/secured-credit-cards-explained-how-they-work-and-when-to-graduate.png`.
- Time-sensitive: issuer deposit minimums, fees, and graduation policies.
- Script issue still open: generate-x-drafts.mjs truncates long descriptions
  mid-word.
- Process note: pushing works again as of 2026-10-06 (Claude GitHub App
  installed on the TeredaTrades org; 10-06 post was initially blocked by the
  session's git proxy).
- Next pending keyword: index 49, "does checking your own credit score hurt it".
---

## 2026-10-06 — Published today's post: "How to Dispute an Error on Your Credit Report (Step by Step)"

### What was done
Published the next pending keyword (index 47, credit pillar). No post had
gone out 2026-10-05 (skipped, not back-filled). Covers pulling all three
reports, gathering proof, disputing with both the bureau and the furnisher,
the 30-day (sometimes 45-day) clock, the three possible outcomes, a worked
example, and common mistakes.

Verified via FTC and CFPB pages (2026-10-06): bureau generally has 30 days to
investigate; furnishers generally must respond within 30 days; free updated
report if anything changes; consumer statement option (bureau may charge a
fee); free weekly reports at AnnualCreditReport.com permanent since
2023-10-13; bureau dispute phone numbers/URLs as listed by CFPB. The 45-day
extension is from the FCRA itself (not re-confirmed on a CFPB page this
session), worded as "in some cases".

Links out to what-hurts-your-credit-score, how-to-build-credit-from-scratch,
credit-utilization-explained; reverse links added to the first two. Hero + pin (`flow` pinVisual) via standard scripts;
first pin label "Get your reports" was edge-to-edge in its box, shortened to
"Pull reports"; pin viewed, clean. X draft hand-edited (script truncates
mid-word). Keyword marked `published`.

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/how-to-dispute-an-error-on-your-credit-report.png`.
- Time-sensitive: bureau contact details and deadlines; refresh later.
- Script issue still open: generate-x-drafts.mjs truncates long descriptions
  mid-word.
- Next pending keyword: index 48, "secured credit cards explained".
---

## 2026-10-04 — Published today's post: "Mobile Money in Africa: M-Pesa and Digital Banking Basics Explained"

### What was done
Published the next pending keyword (index 46, travel-finance). Covers how
mobile money works (SIM-linked wallet, agents, USSD), foreign-visitor setup
(Kenya), limits/fees, why wallets don't travel across borders, backups, and
common scams, with a worked example.

Verified via web search (2026-10-04): GSMA 2026 report (about 2.3B registered
accounts, over US$2T in 2025 transactions, Africa the largest share); Kenya
M-Pesa caps KSh 250,000 per transaction / 500,000 per day / 500,000 balance
(several 2026 guides; some visitor guides describe lower caps for lightly
verified accounts, so the post hedges); foreign registration with passport at
a Safaricom shop (agents may only register Kenyan ID, from secondary
sources); Ethiopia telebirr tens of millions of users vs ~5.2M active M-Pesa
users by end of 2025 (Capital Ethiopia, Rio Times). Cross-border and
interoperability claims are worded as "reports say" (secondary sources).
Scam section is general operator-warning guidance, no figures.

Reverse cross-links added to how-to-manage-money-while-traveling-abroad and
managing-money-in-latin-america-as-a-digital-nomad. Hero + pin (`table`
pinVisual) via standard scripts; pin viewed, clean. X draft hand-edited
(script truncates mid-word). Keyword marked `published`.

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/mobile-money-in-africa-m-pesa-and-digital-banking-basics-explained.png`.
- Time-sensitive: M-Pesa and telebirr limits/fees; refresh later.
- Script issue still open: generate-x-drafts.mjs truncates long descriptions
  mid-word.
- Next pending keyword: index 47, "how to dispute an error on your credit
  report" (first non-travel-finance item in this stretch).
---

## 2026-10-03 — Published today's post: "Managing Money in Latin America as a Digital Nomad: Banking and Currency Basics"

### What was done
Published the next pending keyword (index 45, travel-finance). Framed around
a country-agnostic setup (multi-currency account + no-foreign-fee card +
fee-reimbursing ATM card) with the main habit being to decline dynamic
currency conversion at ATMs/terminals, then brief country notes.

Verified via web search (2026-10-03): Argentina lifted individual currency
controls in April 2025 and 2026 guides put the official/blue/MEP gap at
roughly 1-4% (sources differ on card-rate details, so the post hedges and
says to check a current rate). Mexico bank-account requirements (resident
card, CURP, often RFC, proof of address; some sources say CURP alone gives
a limited basic account) are from secondary guides and are worded loosely.
Nomad-visa income thresholds conflict widely between sources (Colombia
~US$750-1,300, Brazil US$1,500 or US$18,000 savings, Costa Rica/Panama
~US$3,000), so the post gives ranges and tells readers to verify with
official immigration sites. DCC/ATM-fee claims are from expat guides.

Reverse cross-links added to managing-money-in-japan-as-an-expat-or-remote-worker
and managing-money-as-a-digital-nomad. Hero + pin (`table` pinVisual) via the
standard scripts; pin viewed, clean. X draft hand-edited (script truncates
mid-word). Keyword marked `published`.

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/managing-money-in-latin-america-as-a-digital-nomad-banking-and-currency-basics.png`.
- Time-sensitive: Argentina rates and all visa thresholds; refresh later.
- Script issue still open: generate-x-drafts.mjs truncates long descriptions
  mid-word.
- Next pending keyword: index 46, "mobile money in Africa: M-Pesa and
  digital banking basics explained" (travel-finance).
---

## 2026-10-02 — Published today's post: "Managing Money in China: Alipay, WeChat Pay, and Digital Banking Basics"

### What was done
Published the next pending keyword (index 44, travel-finance). Note: no post
had gone out for 2026-10-01 (last publish before this was 2026-09-30), so
that day was skipped; not back-filled.

Verified via web search (2026-10-02): PBOC March 2024 announcement raising
foreign-user mobile-payment limits from US$1,000 to US$5,000 per transaction
and US$10,000 to US$50,000 per year (Xinhua / China Daily / gov.cn); State
Council-backed guidance that cash and bank cards stay accepted (3-star+
hotels, 4A/5A attractions); CNBC/Ant report of a lower unverified allowance
(~US$2,000/yr on Alipay at the time). Travel-blog sources disagree on the
foreign-card fee (3% above CNY 200 vs. waivers) and on bank-account
requirements, so the post hedges both and tells readers to check in-app
terms. P2P-transfer restriction on foreign-card accounts is from secondary
sources and is worded as "reports say".

Reverse cross-links added to how-to-manage-money-while-traveling-abroad and
best-banking-apps-for-digital-nomads. Hero + pin (`table` pinVisual) via the
standard scripts; pin viewed before committing, clean. X draft hand-edited
(script truncated mid-word again). Keyword marked `published`.
`npm run build` passed (60 pages).

### Still open
- X draft ready in `content-pipeline/x-drafts.md`, not manually posted, by
  design. Pin at `public/pins/managing-money-in-china-alipay-wechat-pay-and-digital-banking-basics.png`.
- Time-sensitive: re-check fee and limit terms in the Alipay/WeChat Pay apps
  periodically; sources conflict on them.
- Script issue still open: generate-x-drafts.mjs truncates long descriptions
  mid-word.
- Next pending keyword: index 45, "managing money in Latin America as a
  digital nomad" (travel-finance).
---

## 2026-09-30 — Published today's post: "Best Money Management Apps for UPI and Digital Payments in India (2026)"

### What was done
Published the next pending keyword (index 43, app-comparisons pillar).
Framed around "paying vs. tracking are two jobs": PhonePe / Google Pay /
Paytm as the payment layer, SMS-reading trackers (Money View, Axio, ET
Money; Android only) and Jupiter (neobank) as the understanding layer.
Key mechanics explained: limits belong to the bank account, not the app
(Rs 1 lakh/day, commonly ~20 txns/24h, banks can be lower); every UPI
debit triggers a bank SMS whichever app was used; UPI Lite PIN-free up to
Rs 1,000/txn.

Verified via web search (2026-09-30): August 2026 volume shares (PhonePe
45.9%, Google Pay 32.4%, Paytm 8.1%, per Inc42/NPCI data); the UPI
merchant discount rate framework effective 2026-10-15 (DFS FAQ of
2026-09-15 as reported by Forbes/PIB: 0.4% on merchant payments above
Rs 2,000 capped at Rs 300, P2P and <=Rs 2,000 free, small merchants up
to Rs 1 lakh/month exempt, merchants barred from passing it on; PIL
pending in the Supreme Court); NPCI 30% app-share cap deferred to
2026-12-31. Card-on-bill-page convenience fees (Google Pay 0.5-1% + GST,
PhonePe, Paytm platform fee) come from older secondary sources, so the
post hedges them as "has carried / roughly" and shows a clearly
illustrative Rs 6,000 bill example (Rs 35.40-70.80/bill, ~Rs 425-850/yr).
Tracker feature claims are from SEO-style roundups, so they are kept
general (SMS-based, Android-only, promotions caveat) rather than
feature-by-feature.

Reverse cross-links added to best-budgeting-apps-compared and
epf-vs-ppf-indias-retirement-savings-basics-explained. Hero + pin
(`table` pinVisual, "Rs" instead of the rupee glyph in tableRows to
avoid font risk) generated via the standard scripts; pin viewed before
committing, clean, no clipping. X draft generated, then hand-edited
because the script's auto copy truncated mid-word ("c..."). Keyword
marked `published`. `npm run build` passed (59 pages).

### Still open
- X draft ready in `content-pipeline/x-drafts.md` but not manually posted,
  by design. Pin image at
  `public/pins/best-money-management-apps-for-upi-and-digital-payments-in-india.png`.
- Time-sensitive: re-check after 2026-10-15 (MDR live, any court
  developments) and after the 2026-12-31 NPCI cap deadline; refresh
  market-share figures.
- Script issue worth fixing: generate-x-drafts.mjs still truncates long
  descriptions mid-word (same class as the 09-27 Thailand fix).
- Next pending keyword: index 44, "managing money in China: Alipay, WeChat
  Pay, and digital banking basics" (travel-finance).

## 2026-09-29 — Open items: refresh Eurozone HICP numbers; auto-publish on pause

### TODO: update the Eurozone HICP post once the new numbers are out
`src/content/blog/eurozone-inflation-reports-explained-reading-the-hicp.md`
carries August 2026 figures (Eurostat release of 2026-09-17). Update it
once the actual new data is released: the September flash estimate on
2026-10-02, and the full September release on 2026-10-16 (the flash can be
revised, so the final release is the one to treat as settled). Things to
change: headline rate, the four component rows and their contributions, the
core figure, the national examples, the worked example's rates and totals
(recompute the personal-inflation percentages), the "next release" dates in
"Getting started", the Last updated line, and the pin's `tableRows` (then
regenerate the pin with `npm run pin:generate -- <slug>` and view the PNG
before committing). Set `updatedDate` in frontmatter.

### Auto-publish: ON PAUSE TILL FURTHER NOTICE
The unattended auto-publish idea is shelved at the owner's request.
`content-pipeline/auto-publish-trial.json` now has `enabled: false` and a
pause note, so the workflow skips even if someone edits the expiry date.
Do not resume, re-enable, or extend it unless the owner explicitly asks.
Normal flow stays: daily reminder, human-reviewed posts.

## 2026-09-29 — Published today's post: "Eurozone Inflation Reports Explained: Reading the HICP"

### What was done
Published the next pending keyword (index 42, news-trends pillar).
Explained the HICP release format (flash vs. final, EA21 composition since
Bulgaria joined 2026-01-01), the four component groups with their basket
weights and contributions to the headline, headline vs. core, and the
spread between national rates. Built the worked example from the real
component table so the numbers hang together: a EUR 2,800/month household
lands at ~3.6% personal inflation with a variable energy line vs. ~1.8% on
a fixed-price energy contract.

All figures verified against Eurostat's 2026-09-17 euro indicators release
(August 2026 data): headline 3.2% (flash was 3.3%), July 2.9%, Aug 2025
2.0%, energy 14.3% (weight 9.03%, contributing 1.29pp), services 3.0%,
NEIG 1.2%, food/alcohol/tobacco 1.1%, core 2.4%. Weights and contributions
come straight from the release tables. Next flash (September) is scheduled
2026-10-02; next full release 2026-10-16 — both named in the post.

Cross-linked both directions with the existing ECB rate-decisions post and
the US CPI post (the latter now points euro-area readers here from its
"not for" line).

Hero + pin (`table` pinVisual: Headline 3.2% / Energy 14.3% / Core 2.4%)
generated via the standard scripts; viewed the rendered PNG before
committing per the 09-25 standing note — clean, no clipping. X draft
generated via the standard script. news-trends Pinterest feed regenerated
by the build. Marked the keyword `published` in
`content-pipeline/keyword-queue.json`.

### Still open
- Same X-draft-generated-but-not-yet-manually-posted gap as every prior
  entry, by design. Draft is in `content-pipeline/x-drafts.md`, pin image
  at `public/pins/eurozone-inflation-reports-explained-reading-the-hicp.png`.
- Post has time-sensitive numbers (August 2026 HICP). After the 2026-10-02
  flash / 2026-10-16 release, the "Last updated" note and figures will be
  stale — worth a refresh pass then.
- Retroactive log: the 2026-09-28/29 "Thailand Digital Nomad Visa and Money
  Basics" post (travel-finance, commit 36ad7a3, pubDate 2026-09-28, plus
  follow-up 8acd743 tightening its X draft copy) was published without a
  NOTES.md entry; logged here so the record is complete.
- Next pending keyword is index 43, "best money management apps for UPI and
  digital payments in India" (app-comparisons).

## 2026-09-27 — Published today's post: "Japan's NISA Program Explained: Tax-Free Investing Basics"

### What was done
Published the next pending keyword (index 40, investing-basics pillar).
Covered NISA's two-pillar structure (Tsumitate for scheduled fund
investing, Growth for stocks/ETFs/lump sums), the actual post-2024-reform
limits (¥1.2M/¥2.4M annual per pillar, ¥18M lifetime cap — the lifetime
figure is the one that actually binds, not the annual one), the removal
of the old system's 5/20-year tax-free expiry, the tax-residency
requirement for foreign residents (and that gains become taxable again
after permanently leaving Japan), and specifically called out the
new-for-2026 development that NISA-style accounts reopened to children
under 18 via the tax reform bills the National Diet passed March 31,
2026 — flagged clearly as new, not a rehash of the 2024 redesign.
Verified all figures via web search across several independent sources
(RetireJapan, Nippon.com, Interactive Brokers Japan, a 2026-dated expat
investing guide) rather than relying on training data, same bar as every
prior country-specific figure on this site.

Added reverse cross-links from both the UK ISA and TFSA vs RRSP posts,
tying the three tax-advantaged-account explainers together. Also caught
and fixed an overstated claim already sitting in the UK ISA post ("no
equivalent status abroad") while adding its outbound link — worth a
general reminder to read the sentence around a link before just
inserting one, since it surfaced an unrelated small accuracy issue.

Generated hero + pin (`table` pinVisual: Tsumitate/Growth/lifetime cap
rows, same shape as the UK ISA post's pin) via the standard scripts;
viewed the rendered PNG before committing per the standing note from the
09-25 entry — clean, no clipping. Generated X draft via the standard
script. Regenerated the investing-basics pillar's Pinterest feed (5 → 6
approved posts). Marked the keyword `published` in
`content-pipeline/keyword-queue.json`.

`npm run build` passed clean (56 pages) before pushing directly to main;
both `Deploy to GitHub Pages` and `Close post reminder on publish`
Actions confirmed green afterward via the API.

### Still open
- Same X-draft-generated-but-not-yet-manually-posted gap as every prior
  entry, by design (posting is manual, not automated) — draft is ready
  in `content-pipeline/x-drafts.md`, pin image at
  `public/pins/japans-nisa-program-explained-tax-free-investing-basics.png`.
- Pinterest's RSS auto-publish takes up to ~24h to turn this into an
  actual pin on the Investing Basics board — not a bug if it's not
  showing up immediately, see the 2026-08-25 entry for the full check
  order if it's still missing after a day.
- Next pending keyword is index 41, "Thailand digital nomad visa and
  money basics: banking, taxes, and cost of living" (travel-finance).



### What was done
Published the next pending keyword (index 38, app-comparisons pillar).
Framed it as an explainer rather than a straight comparison, since the
keyword itself ("...explained") is asking how the calculators work, not
just which is best: opened with the shared month-by-month rollover
mechanic every debt payoff calculator runs underneath, then snowball vs.
avalanche vs. hybrid as the one real choice a user makes, before comparing
four free tools — Undebt.it (most methods, free tracking), Unbury.me
(simplest, no-account one-time answer), Ramsey's calculator (snowball
only, opinionated by design), and Vertex42's spreadsheet (full formula
visibility, no web app). Verified current average credit card APR via web
search (~21% across all accounts, ~21.5% on interest-accruing balances,
per Federal Reserve data as of Q1 2026) rather than reusing an older
figure from memory, and avoided citing the sketchier SEO-mill calculator
sites that turned up in search (cashlendy, debtmeltpro, payoffdebtcalc)
in favor of naming actual named tools with a real track record.

Cross-linked both directions with the existing `best-debt-payoff-apps-
compared` post: this one points there for anyone who wants a bank-synced
app instead of a manual-entry calculator, and added a reverse link from
that post's intro pointing here for anyone who just wants a one-time date
with no app.

Generated hero + pin (`flow` pinVisual: List debts → Pick a method → See
your date) via the standard scripts. First title attempt ("Debt Payoff
Calculator Explained: How They Work and Which Free One to Use") clipped
on the pin — same class of bug as the 09-05 flow-visual wrap issue, just
from an overlong title this time rather than a bad wrap heuristic. Fixed
by shortening the title to match the target keyword exactly ("Debt Payoff
Calculator Explained") and regenerating; confirmed clean by viewing the
PNG before committing. Generated X draft via the standard script.
Regenerated the app-comparisons pillar's Pinterest feed. Marked the
keyword `published` in `content-pipeline/keyword-queue.json`.

`npm run build` passed clean (54 pages) before pushing directly to main;
both `Deploy to GitHub Pages` and `Close post reminder on publish`
Actions confirmed green afterward via the API.

### Still open
- Same X-draft-generated-but-not-yet-manually-posted gap as every prior
  entry — draft is ready in `content-pipeline/x-drafts.md`, pin image at
  `public/pins/debt-payoff-calculator-explained.png`.
- Next pending keyword is index 39, "best banking apps for Australians
  compared" (app-comparisons).
- Worth a standing note for future sessions: when using a `flow` or
  `table` pinVisual, check the actual title length against the pin's
  rendered output before committing, not just the wrap-heuristic bug
  fixed on 09-05 — a title that's simply too long for three lines clips
  the same way a bad-wrap title does, and the fix (shorten the title) is
  different from that bug's fix (reword one flow-step label).

## 2026-09-24 — Published today's post: "EPF vs PPF: India's Retirement Savings Basics Explained"

### What was done
Published the next pending keyword (index 37, saving pillar). Researched
current 2026 figures via web search across several independent sources
rather than relying on training data, since both rates move on their own
schedules: EPF's 8.25% (EPFO, declared annually, holding since FY 2024-25),
PPF's 7.1% (Ministry of Finance, revised quarterly), the 12%/12%
contribution split with the EPS carve-out (only 3.67% of the employer's
12% actually reaches EPF, the other 8.33% goes to a separate pension
scheme), the ₹2.5 lakh EPF tax-free-interest threshold, and PPF's 15-year
lock-in with partial withdrawals only from the 7th financial year — cross-
checked across multiple sources since a few disagreed on the exact partial-
withdrawal start year (6th vs 7th) before settling on the majority/EPFO-
consistent answer.

Framed the whole post around the "mandatory + employer-linked" vs.
"voluntary + self-opened" distinction, since that's the actual decision
point (most people don't choose between EPF and PPF — salaried employees
get EPF automatically and separately decide whether to also open PPF).
Included a worked example contrasting a salaried EPF saver's 30-year
horizon against a self-employed PPF saver's 15-year lock-in at the same
~8% ballpark rate, to make the horizon difference concrete rather than
just stating it.

Linked forward to `how-to-save-money-on-a-low-income` and two
investing-basics posts (`index-funds-explained-for-beginners`,
`how-to-start-investing-with-little-money`) as natural next steps; didn't
force a reverse cross-link into an existing same-pillar post since none of
the current saving-pillar posts (US-focused low-income saving, UK ISAs)
were a natural fit for a reverse link into an India-specific retirement
post.

Generated hero + pin (`table` pinVisual, following the same pattern as the
UK ISAs post — EPF rate / PPF rate / PPF lock-in as the three rows) and X
draft via the standard scripts. Regenerated the saving pillar's Pinterest
feed (now 6 approved posts). Marked the keyword `published` in
`content-pipeline/keyword-queue.json`.

`npm run build` passed clean (53 pages) before pushing.

### Still open
- Same X-draft-generated-but-not-yet-manually-posted gap as every prior
  entry — draft is ready in `content-pipeline/x-drafts.md`, pin image at
  `public/pins/epf-vs-ppf-indias-retirement-savings-basics-explained.png`.
- Next pending keyword is index 38, "debt payoff calculator explained"
  (app-comparisons).

## 2026-09-23 — Added 11 keywords to the queue (credit-pillar gap fix)

Queue review showed credit at only 4 posts total (all published, 0
pending) against travel-finance at 10 and app-comparisons at 9.
Proposed a batch skewed toward credit, checked it against the user's
"not too US-centric" note, and swapped out three ideas that were
US-only concepts before adding: credit freeze vs. credit lock (a US
legal mechanism, no clean equivalent elsewhere) became "what actually
makes up a credit score," CDs vs. HYSA became "term deposits vs
high-yield savings accounts" (keeping the globally-used term, CD as
an aside rather than the framing), and Roth vs. traditional IRA (pure
US tax code) became Singapore's CPF — consistent with the UK/Canada/
Australia/India/Japan retirement and tax-account posts already in the
queue.

Added, all `pending`:
- credit: how to dispute an error on your credit report; secured
  credit cards explained; does checking your own credit score hurt
  it; what actually makes up a credit score (and what doesn't)
- saving: how to build a sinking fund for irregular expenses; term
  deposits vs high-yield savings accounts
- budgeting: how to budget as a couple with separate finances;
  6-month savings challenge templates that actually work
- investing-basics: Singapore's CPF explained; what a target-date
  fund actually does
- news-trends: what a recession actually means for your personal
  finances

Queue is now 58 total, 21 pending. No build/publish this entry — just
the queue file.

## 2026-09-23 — Published today's post: "Free Budgeting Calculator Templates Compared (2026)"

### What was done
Published the next pending keyword (index 36, app-comparisons pillar).
Researched current free options via web search across several
independent 2026 roundups rather than relying on training data, since
free template availability and Tiller's pricing change: Google Sheets'
built-in Monthly Budget template, Vertex42's Personal/Family Budget
Spreadsheet, Aspire Budgeting (a complete free zero-based system in
Google Sheets), Tiller's free static Foundation Template (deliberately
distinguished from Tiller's paid ~$79-99/yr auto-bank-sync product,
since multiple sources flagged that confusion), and NerdWallet's
50/30/20 online calculator as the "one-time answer, not an ongoing
system" contrast case. Framed the whole post around the
calculator-vs-template distinction implied by the keyword itself,
since conflating the two is the likely reason someone abandons
budgeting after one session.

Added reverse cross-link from `best-budgeting-apps-compared`'s closing
section pointing to this post (spreadsheet templates as the non-app
alternative), and this post links back to that one (apps as the fix
once manual spreadsheet entry stops scaling) — same
sister-post-in-both-directions pattern as the Japan post yesterday.

Generated hero + pin (default `icon` pin visual, following the
app-comparisons pillar's existing convention of not using a custom
pinVisual) and X draft via the standard scripts. Regenerated all
Pinterest feeds (app-comparisons feed now has 5 approved posts).
Marked the keyword `published` in `content-pipeline/keyword-queue.json`.

`npm run build` passed clean (52 pages) before pushing.

### Still open
- Same X-draft-generated-but-not-yet-manually-posted gap as every
  prior entry.
- Next pending keyword is index 37, "EPF vs PPF: India's retirement
  savings basics explained" (pillar not yet checked).

## 2026-09-22 — Published today's post: "Managing Money in Japan as an Expat or Remote Worker"

### What was done
Wrote and published the next pending travel-finance keyword from the
queue (index 35, first `pending` item after 35 straight `published`
entries). Session run via Claude chat with a manually-provided GitHub
PAT, same pattern as prior chat-based sessions.

Researched current (2026) specifics via web search rather than relying
on training data, since visa/banking rules in this space move fast:
the digital nomad visa's actual scope (Designated Activities status,
~¥10M income requirement, no residence card issued, generally
non-renewable 6-month stay — narrower than people assume from
Portugal/Spain-style comparisons), the residence-card + jūminhyō
requirement that gates all Japanese bank accounts regardless of how
long someone's been there, the now-outdated "6-month wait" myth (Japan
Post Bank/Rakuten/Sony generally don't apply it), and Japan's actual
tax-residency test — a non-permanent/permanent-resident split based on
domicile and a five-year look-back, not the 183-day rule most nomads
carry over from other countries. Structured around the specific
mistake pattern (assuming rules from elsewhere transfer directly) with
a worked example (a spouse-visa contractor navigating account opening
and remittance timing) and a common-mistakes section.

Added a reverse cross-link from `best-banking-apps-for-digital-nomads`'
closing section pointing to the new post, since the digital nomad
visa's no-residence-card gap makes Wise-style banking the default
rather than a backup — same cross-linking pattern as prior publishes.

Generated hero and pin (default `icon` pin visual — kept it simple
since the post doesn't have a natural flow/table structure) via the
standard template scripts, plus an X draft via `generate-x-drafts.mjs`.
Regenerated the travel-finance Pinterest feed. Marked the keyword
`published` in `content-pipeline/keyword-queue.json`.

Ran a full `npm run build` before pushing anything — passed clean (51
pages, no errors) — then pushed to `main` (commit `87dc064`).

### Still open
- X draft for this post is generated but not yet manually posted —
  same generate-vs-post gap flagged in the 09-20 engagement-strategy
  entry below.
- Next pending keyword in the queue is index 36, "free budgeting
  calculator templates compared" (app-comparisons).

## 2026-09-21 — Traffic snapshot logged (75 visits / 38 days, end of week 6)

Saved a GoatCounter screenshot (quarter view, 2026-08-15 to 2026-09-21)
to `content-pipeline/analytics/2026-09-21-goatcounter-traffic.png` and
wrote the matching `2026-09-21-traffic-summary.md`, same format as the
three prior snapshots. Originally requested as "end of the 4th week";
corrected to **week 6** after the user confirmed the flag — the site
launched 2026-08-15, so 38 days in lands there by the same counting
the 09-06 ("week 3") and 09-13 ("week 4") snapshots used. Week 5 has
no snapshot of its own; this one covers the gap.

Headline read: growth has slowed (75 visits, up from 67 at 09-13 —
roughly 0.9/day added, versus ~1.8/day in the stretch before that).
Home page still absorbing nearly all of the growth; no individual post
has broken out. Ethiopia/US split (55%/33%) held roughly steady for
the first time rather than swinging, which may mean it's stabilizing,
though one reading isn't enough to confirm that. Still far too low a
volume for any ad-network economics to mean anything.

## 2026-09-21 — Published today's post: "The Beginner's Financial Order of Operations: Budget to Invest"

### What was done
Wrote and published the next pending keyword from the queue (budgeting
pillar, index 34 of the priority-ordered list — the first `pending`
item after 34 straight `published` entries). Session run via Claude
chat with a manually-provided GitHub PAT, same pattern as prior
chat-based sessions.

Structured as the site's first "order of operations" piece: starter
buffer → employer match → high-interest debt → full emergency fund →
remaining tax-advantaged room → taxable investing → low-interest debt
vs. more investing, each step justified rather than just listed.
Flagged as US-centric on the tax-advantaged-account step specifically,
and cross-linked out to the UK/Canada equivalents for those
readers rather than assuming a US audience throughout. Included a
worked $500/month example and a common-mistakes section
(`depthReviewed: true`, `pinApproved: true` from the start, same
two-tier-model shortcut used for prior full-depth posts).

Added a reverse cross-link from `how-to-start-investing-with-little-
money`'s intro (which already gestured at "order of operations"
without fully covering it) pointing to this new, fuller post — same
cross-linking pattern as prior publishes.

Generated hero (`public/heroes/financial-order-of-operations.png`) and
pin (`public/pins/financial-order-of-operations.png`, using the `flow`
pin visual — `["Starter buffer", "Employer match", "High-interest
debt", "Invest"]` — a good fit since the topic is literally a
sequence, first post to use `flow` instead of the default `icon`) via
the standard template scripts, plus an X draft via
`generate-x-drafts.mjs`. Regenerated the Pinterest budgeting feed.
Marked the keyword `published` in `content-pipeline/keyword-queue.json`.

Ran a full `npm run build` before pushing anything — passed clean (50
pages, no errors) — then pushed to `main` (commit `18da5aa`).

### Still open
- No Pinterest re-check yet on whether the 09-13 snapshot's first-ever
  Pinterest referral (logged in `content-pipeline/analytics/`) has been
  followed by a second one — see today's traffic snapshot above, not
  yet as of this session.
- X draft for this post is generated but not yet manually posted — same
  generate-vs-post gap flagged in the 09-20 engagement-strategy entry
  below.



## 2026-09-20 — Email signup went live: real Kit form wired in

Walked through Kit's onboarding and form-creation flow live
(screenshots from the user's browser, step by step): "No" on already
using an email tool, "Blogger" as creator type, "Grow my list" as the
goal, "Inline" display format (so Kit's own layout doesn't fight with
the site's placements), "Clare" template (plainest available, least to
strip visually). Caught and declined a card-required upsell modal for
the Creator plan's $390/yr annual trial-to-paid flow — clicked "I'll
do this later" instead, confirmed no card was ever entered, so the
14-day trial referenced elsewhere in Kit's UI will just lapse to the
free Newsletter plan with nothing charged.

Pulled the real form ID (`9939797`) from the HTML-embed tab's
`action="https://app.kit.com/forms/9939797/subscriptions"` — the
account's Kit subdomain is `money-matters-daily.kit.com` (relevant
mainly if a hosted landing page or the JS-embed variant is ever used
instead; not used here). Set `KIT_FORM_ID = '9939797'` and `live =
true` in `EmailSignup.astro`, rebuilt, confirmed the correct action
URL and both variants render in the built `dist/index.html`, pushed to
main (commit `f9de2f7`).

**Signup is now fully live** on the homepage, site-wide footer, and
end of every post — no remaining setup step. One dependency to keep in
mind: the Kit form itself must stay in its "Save & Publish"ed state in
the Kit dashboard, or the embed will start failing even though the
site's code hasn't changed.

## 2026-09-20 — Swapped email signup from Buttondown to Kit (ConvertKit)

Reconsidered the earlier Buttondown pick after comparing feature sets:
Kit's free tier covers up to 10,000 subscribers vs. Buttondown's much
smaller free cap, and gives room to grow into automation or a paid
newsletter later without migrating providers. Traded away Buttondown's
slightly simpler setup for that headroom.

Rewrote `src/components/EmailSignup.astro` to use Kit's classic
plain-HTML form embed rather than their JS-enhanced one — same
no-added-tracking-script approach as before. Action URL is
`https://app.kit.com/forms/<KIT_FORM_ID>/subscriptions`, field name
`email_address`, no hidden fields needed (simpler than Buttondown's
popup-window submit pattern). Verified the live-form markup renders
correctly by temporarily flipping `live` to `true` with a placeholder
form ID, checked the built HTML, then reverted to `live = false`
before committing. Placement (homepage/footer/every post) unchanged.
Pushed to main (commit `cf51c18`).

**Still pending:** create the actual Kit account and a form (Grow >
Landing Pages & Forms > new Form > HTML embed tab, to get the numeric
form ID), then set `KIT_FORM_ID` and flip `live` to `true` — same
one-step remaining setup as before, just for Kit instead of
Buttondown.

## 2026-09-20 — Email signup component added (site-wide, placeholder pending Buttondown account)

Built out email capture ahead of any paid-traffic spend, since sending
paid clicks at a site with no way to retain a visitor beyond one
pageview was flagged as the wrong order of operations. Chose
Buttondown over ConvertKit/Mailchimp — free tier, plain-HTML embeddable
form (no JS/tracking script needed), and fits the site's existing
no-cookie-banner/GoatCounter-only privacy stance better than the
heavier marketing-suite alternatives.

Added `src/components/EmailSignup.astro`, a single component with
three copy variants (`footer`, `homepage`, `post`) wired in three
places: `BaseLayout.astro` footer (site-wide, every page), the
homepage intro (`index.astro`), and the end of every blog post
(`[slug].astro`, after the in-content ad, before "Keep reading").
Confirmed via built HTML output that each page gets the right
variant(s): homepage shows homepage+footer, every post shows
post+footer, everything else (about/contact/etc.) shows just footer.

**Not yet functional** — no Buttondown account exists yet, so the
component ships with a `live = false` flag: it renders the heading and
blurb but shows "Signup opening soon" instead of a real form, so
nothing 404s on submit. Once a Buttondown account is created, flip
`live` to `true` and set `BUTTONDOWN_USERNAME` in
`EmailSignup.astro` to the real username — that's the only remaining
step, no other code changes needed. Committed and pushed to main
(commit `0fcefd2`).

## 2026-09-20 — Confirmed email signup working end-to-end (live subscriber test)

Closed out the email-capture work with a real test rather than just
trusting the build: user submitted a real address through the site's
footer form, got Kit's default "check your email" success message,
received the double opt-in confirmation email (from
`contact@moneymattersdaily.money` via Kit's sending infrastructure),
clicked through, and landed on Kit's "Subscription confirmed!" page.
Confirmed double opt-in is expected behavior (not a bug) — standard
across Kit/Buttondown/Mailchimp alike, exists for deliverability
(keeps bots/typos/pranks off the list) and spam-law compliance
(CAN-SPAM/GDPR), and is on by default. End-to-end flow is verified
working; no code changes this entry, verification only. Test
subscriber may be worth deleting from Kit's Subscribers tab before
real traffic arrives, at the user's discretion.

This closes the email-capture item from the engagement-boosting
discussion below — everything on that list except backlinks/PR and
Reddit-forum participation is now either live (email capture,
Pinterest auto-publish via RSS) or was already running before this
session (article cadence, cross-linking).

## 2026-09-20 — Engagement-boosting strategy discussion (backlinks, social cadence, paid ads, email, trust signals)

User asked for the best way to boost the site's engagement. Assessed
that the site wasn't short on content (36 posts, 31 depth-reviewed)
but was short on distribution, and laid out priorities in order:

1. **Backlinks** — flagged as still at zero and unstarted since it was
   first raised in August. Suggested digital-PR pitches timed to
   reactive-evergreen posts (e.g. the Fed/ECB rate posts) while the
   news hook is fresh, resource-page link building, and guest posts on
   adjacent (non-competing) blogs.
2. **Close the generate-vs-post gap on social** — pins and X drafts
   were being generated for every post but X posting had consistently
   lagged behind generation; recommended either committing to same-day
   posting or batching a backlog session.
3. **Revisit the Reddit/forum posting ban** — originally deferred in
   August pending analytics + enough content depth to not look thin;
   both conditions are now met (GoatCounter live, 31/36 posts
   depth-reviewed), so reconsidered it as viable now, with the
   caveat that it means answering real questions genuinely, not
   dropping links.
4. **Email capture** — flagged as the missing piece that turns
   one-time visitors into repeat ones; this is what led directly into
   the email-signup build documented below.
5. **Trust signals** — a "Reviewed by" byline was previously deferred
   pending a real reviewer process; suggested revisiting now that
   there's enough content runway to make it meaningful.

Separately, user asked about paying for impressions. Advised caution:
personal-finance keyword CPCs (Google/Meta) are typically expensive
relative to this site's likely display-ad RPM, so cold paid clicks
into a site with no way to retain a visitor would likely lose money.
Recommended a **small Pinterest Ads test** (~$30-50, one week, on an
already-performing pin) as the one paid channel worth trying now,
since it complements the existing organic Pinterest presence and has
lower CPCs than Google/Meta for this niche; recommended holding off on
Google/Meta Ads specifically until there's an email list or other way
to retain paid-traffic value — which is what triggered building email
capture next (see entries below).

## 2026-09-20 — Published today's post: "How European Central Bank Rate Decisions Affect Your Money"

### What was done
Wrote and published the next pending news-trends keyword from the
queue ("how European Central Bank rate decisions affect your
money"). Session run via Claude chat with a manually-provided GitHub
PAT, same pattern as prior chat-based sessions.

Timed well with an actual news hook: the ECB raised its deposit
facility rate to 2.50% (from 2.25%) effective 16 September 2026 —
verified via the ECB Data Portal and De Nederlandsche Bank's rate
page, not training data. Structured as the euro-area counterpart to
`what-fed-rate-decisions-mean-for-you`, but scoped around what's
actually different from the Fed version rather than a straight port:
the ECB's three separate rates (deposit facility, MRO, marginal
lending) vs. the Fed's single target range, and Euribor as the
transmission mechanism for variable-rate mortgages instead of a
US-style variable APR. Included a worked example (a €200k
Euribor-linked mortgage, verified with an actual amortization
calculation rather than eyeballed numbers) and the market-implied
67% probability of a further hike at the 29 October 2026 meeting,
cited as a point-in-time estimate.

Added a reverse cross-link from `what-fed-rate-decisions-mean-for-you`'s
closing line pointing to this new post, same pattern as prior
cross-link additions.

**Pipeline run after drafting:**
- `node scripts/generate-hero.mjs how-european-central-bank-rate-decisions-affect-your-money`
  → `public/heroes/how-european-central-bank-rate-decisions-affect-your-money.png`
- `node scripts/generate-pin.mjs how-european-central-bank-rate-decisions-affect-your-money`
  (default news-trends megaphone icon, no override — checked the
  rendered PNG directly, clean) → `public/pins/how-european-central-bank-rate-decisions-affect-your-money.png`
- `node scripts/generate-x-drafts.mjs how-european-central-bank-rate-decisions-affect-your-money`
  → added one section to `content-pipeline/x-drafts.md`; trimmed the
  frontmatter description by a few characters after the first
  generation produced an awkward mid-word truncation right at X's
  280-char limit, then regenerated clean
- `content-pipeline/keyword-queue.json` — marked this keyword
  `published` via a single targeted string-replace
- `npm run build` — clean, 49 pages; `npm run content:depth-status`
  confirmed this post correctly not flagged pending (31 done, 5
  pending — all pre-existing, none new)
- Committed and pushed directly to `main` (commit `2c27981`)

### Open items
- Pin image and X draft are generated/committed but **not yet
  manually posted to Pinterest/X** — same manual step as every prior
  post; this session's user intended to post both manually with the
  generated assets.
- Everything else in the queue still pending, same ~1/day cadence (10
  pending after this one).

## 2026-09-19 — Published today's post: "Tax Residency Basics for Digital Nomads"

### What was done
Wrote and published the next pending travel-finance keyword from the
queue ("tax residency basics for digital nomads"). Session run via
Claude chat with a manually-provided GitHub PAT, same pattern as
prior chat-based sessions.

Scoped as a genuine deep-dive distinct from the existing
`managing-money-as-a-digital-nomad` post, which only flags tax
residency briefly (confirm it, see an accountant) rather than
explaining the mechanic. This post covers: why the 183-day rule is
necessary-but-not-sufficient (permanent home, center of vital
interests, habitual abode, and citizenship can all trigger residency
below that threshold — UK Statutory Residence Test cited as the
sharpest example), the OECD Article 4 treaty tie-breaker cascade and
that it resolves taxing rights but not necessarily dual filing
obligations, why "resident nowhere" is a documented claim rather than
an automatic status, US-specific worldwide citizenship-based taxation
and the FEIE (verified current 2026 figure — $132,900, confirmed via
KPMG's citation of IRS Notice 2026-25 after finding conflicting
$130,000 figures on lower-authority sites), and that digital nomad
visas answer legal-stay questions, not tax-residency questions.
Deliberately did not name specific countries' current visa/incentive
programs in detail (e.g. Portugal's post-NHR regime) since that's a
fast-moving, country-specific rabbit hole better suited to its own
future post than a paragraph here.

Added reverse cross-links in both directions: from
`managing-money-as-a-digital-nomad`'s tax section, and from
`multi-currency-budgeting-for-remote-workers`'s closing section (that
post covers the currency-mechanics half of the same nomad lifestyle,
this one covers the legal-residency half).

**Pipeline run after drafting:**
- `node scripts/generate-hero.mjs tax-residency-basics-for-digital-nomads`
  → `public/heroes/tax-residency-basics-for-digital-nomads.png`
- `node scripts/generate-pin.mjs tax-residency-basics-for-digital-nomads`
  (default icon visual, no pinIcon override — checked the rendered
  PNG directly, clean) → `public/pins/tax-residency-basics-for-digital-nomads.png`
- `node scripts/generate-x-drafts.mjs tax-residency-basics-for-digital-nomads`
  → added one section to `content-pipeline/x-drafts.md`
- `content-pipeline/keyword-queue.json` — marked this keyword
  `published` via a single targeted string-replace (confirmed as a
  one-line diff)
- `npm run build` — clean, 48 pages; `npm run content:depth-status`
  confirmed this post correctly not flagged pending (30 done, 5
  pending — all pre-existing, none new)

### Open items
- Pin image and X draft are generated/committed but **not yet
  manually posted to Pinterest/X** — same manual step as every prior
  post.
- Everything else in the queue still pending, same ~1/day cadence (14
  pending after this one).

## 2026-09-18 — Published today's post: "Best Budgeting Apps for Canadians Compared" (logged late)

### What was done
Wrote and published the next pending app-comparisons keyword from the
queue ("best budgeting apps for Canadians compared"). Session run via
Claude chat with a manually-provided GitHub PAT, same pattern as prior
chat-based sessions.

Deliberately scoped this around what the existing (US-first)
`best-budgeting-apps-compared.md` post doesn't cover: real Canadian
bank sync, CAD vs. USD pricing, and TFSA/RRSP visibility. Picked five
apps for that specific angle — YNAB (zero-based, works with Canadian
banks, but USD-only pricing and no TFSA/RRSP concept), KOHO
(Canadian-built prepaid card with budgeting built in, but only tracks
its own card), PocketSmith (calendar-based forecasting, NZ-built,
flagged its own site's caveat about inconsistent Canadian bank feeds
via Yodlee/Plaid), Wealthica (Canadian aggregator for net worth +
registered accounts), and Wealthsimple's built-in tracker (free but
existing-customers-only). Verified current pricing/positioning via web
search rather than relying on training data, and deliberately left out
a newer Canadian-built competitor whose only findable coverage was its
own heavily promotional competitor-comparison pages, to avoid citing
marketing claims as neutral fact.

Added a reverse cross-link from `tfsa-vs-rrsp-canadas-tax-advantaged-accounts-explained`'s
"Getting started" section pointing to this new post, so the two posts
reference each other in both directions (same pattern as the
2026-09-16 multi-currency post).

**Pipeline run after drafting:**
- `node scripts/generate-hero.mjs best-budgeting-apps-for-canadians-compared`
  → `public/heroes/best-budgeting-apps-for-canadians-compared.png`
- `node scripts/generate-pin.mjs best-budgeting-apps-for-canadians-compared`
  (used `pinIcon: "mapleLeaf"` in frontmatter, same icon as the TFSA vs
  RRSP post, since this is Canada-specific but not tied to a distinct
  visual mode like a table or flow) → `public/pins/best-budgeting-apps-for-canadians-compared.png`
  — checked the rendered PNG directly this time given the 2026-09-16
  table-wrapping bug; no issues with the icon layout
- `node scripts/generate-x-drafts.mjs best-budgeting-apps-for-canadians-compared`
  → added one section to `content-pipeline/x-drafts.md`
- `content-pipeline/keyword-queue.json` — marked this keyword
  `published` via a single targeted string-replace (confirmed as a
  one-line diff)
- `npm run build` — clean, 47 pages; `npm run content:depth-status`
  confirmed this post correctly not flagged pending (29 done, 5
  pending — all pre-existing, none new)
- Committed and pushed directly to `main` (commit `b77cab3`); `Deploy
  to GitHub Pages` and `Close post reminder on publish` Actions runs
  both completed successfully

Also spot-checked the dormant `auto-publish-trial` workflow, since it
fired on its 2026-09-17 cron: confirmed it correctly no-op'd (its
`expiresAt` in `content-pipeline/auto-publish-trial.json` is
2026-08-29, well past), no unattended post was created.

### Open items
- Pin image and X draft are generated/committed but **not yet
  manually posted to Pinterest/X** — same manual step as every prior
  post.
- This entry was written a session late (during the 2026-09-19
  session) — the work itself happened same-day on 2026-09-18, but
  NOTES.md wasn't updated until the next session caught the gap. Worth
  double-checking NOTES.md got updated at the end of a session before
  treating a publish as fully wrapped up.
- Everything else in the queue still pending, same ~1/day cadence (15
  pending after this one).

## 2026-09-16 — Published today's post: "Multi-Currency Budgeting for Remote Workers"

### What was done
Wrote and published the next pending travel-finance keyword from the
queue ("multi-currency budgeting for remote workers"). This session
was run via Claude chat with a manually-provided GitHub PAT, same
pattern as prior chat-based sessions.

Deliberately scoped this to be distinct from the existing
`managing-money-as-a-digital-nomad` post rather than a rehash: that
post covers banking setup, currency risk at a high level, and taxes;
this one covers the actual month-to-month budgeting mechanic — what
exchange rate to plan around, how to size a currency buffer, and how
often to rebudget. Core method: budget off a rate near the weak end of
the currency pair's recent 6-12 month range (not today's rate), treat
the difference on favorable months as buffer/savings rather than
spendable, and only rebuild the budget when the real rate has moved
outside that assumed range for a sustained period — not on every
fluctuation. Worked example: $4,000/month USD paycheck budgeted in
EUR, naive (today's-rate) approach vs. conservative-rate approach,
showing a concrete shortfall the naive approach produces in a bad
month. Also gave conversion fees their own short section as a budget
line distinct from the exchange rate itself, rather than folding fees
into the rate discussion.

Added a reverse cross-link from `managing-money-as-a-digital-nomad`'s
currency-risk section pointing to this new post for the budgeting
mechanic, so the two posts reference each other in both directions.

**Pin generation caught a real rendering bug**: the first `tableRows`
draft used full-sentence labels/values ("Budget at a buffer rate" /
"Absorbs normal swings"), and `generate-pin.mjs`'s table renderer has
no width-aware wrapping — label and value text overlapped badly on
the rendered PNG. Fixed by shortening to short label/value pairs
("Today's rate" / "Risky", "Buffer rate" / "Safer", "Recheck" /
"Monthly"), matching the length the existing working table examples
(e.g. the UK credit-scores post) actually use. Worth noting in case
a future post's table pin looks broken: check label/value length
before assuming a code bug.

**Pipeline run after approval:**
- `node scripts/generate-hero.mjs multi-currency-budgeting-for-remote-workers`
  → `public/heroes/multi-currency-budgeting-for-remote-workers.png`
- `node scripts/generate-pin.mjs multi-currency-budgeting-for-remote-workers`
  (run twice, second time after shortening `tableRows` per the bug
  above) → `public/pins/multi-currency-budgeting-for-remote-workers.png`
- `node scripts/generate-x-drafts.mjs multi-currency-budgeting-for-remote-workers`
  → added one section to `content-pipeline/x-drafts.md` (copy-paste
  draft, not auto-posted, per the standing X-automation hold)
- `content-pipeline/keyword-queue.json` — marked this keyword
  `published` via a single targeted string-replace, confirmed as a
  one-line diff (17 pending → 16 pending)
- `npm run build` — clean, 46 pages; `npm run content:depth-status`
  confirms this post correctly not flagged pending (28 done, 5
  pending — all pre-existing, none new)
- Committed and pushed directly to `main` (commit `48b395d`); `Deploy
  to GitHub Pages` and `Close post reminder on publish` Actions runs
  both completed successfully.

Normal human-in-the-loop flow throughout (draft reviewed in this
session, then pipeline scripts run and pushed directly) — not the
unattended `auto-publish-trial`/`generate-post.mjs` path, which
remains closed per the 2026-08-29 entry below.

### Open items
- Pin image and X draft are generated/committed but **not yet
  manually posted to Pinterest/X** — same manual step as every prior
  post; this session had no Pinterest/X credentials, only the GitHub
  PAT.
- Everything else in the queue still pending, same ~1/day cadence
  (16 pending).

## 2026-09-14 — Published today's post: "How Superannuation Works: Australia's Retirement Savings Explained"

### What was done
Wrote and published the next pending investing-basics keyword from the
queue ("how superannuation works: Australia's retirement savings
explained"). First non-country-specific post to cover a non-US/UK/Canada
retirement system directly (Australian super), matching the pattern
already set by the UK ISA and TFSA/RRSP posts.

Verified current figures via web search before writing rather than
trusting training-data numbers, since super rates/caps change by
legislation: SG rate 12% (effective 1 July 2025, final scheduled
increase, no further legislated rise), concessional contributions cap
$32,500 for 2026–27 (up from $30,000), non-concessional cap $130,000 for
2026–27 (up from $120,000, bring-forward $390,000), preservation age 60
for anyone born after 30 June 1964, maximum contribution base $270,830.
Worked example: $90,000 OTE → $10,800/year employer contribution →
$324,000 over 30 years from contributions alone. Cited the ATO's key
superannuation rates and thresholds page directly and flagged in the
post itself that caps change by legislation and should be checked before
relying on them near a cap. Cross-linked to
`compound-interest-explained-simply` for the compounding-over-decades
mechanic.

**Pipeline run after approval (same flow as 2026-09-13):**
- `node scripts/generate-hero.mjs how-superannuation-works-australias-retirement-savings-explained`
  → `public/heroes/how-superannuation-works-australias-retirement-savings-explained.png`
- `node scripts/generate-pin.mjs how-superannuation-works-australias-retirement-savings-explained`
  → `public/pins/how-superannuation-works-australias-retirement-savings-explained.png`
- `node scripts/generate-x-drafts.mjs how-superannuation-works-australias-retirement-savings-explained`
  → added one section to `content-pipeline/x-drafts.md` (copy-paste
  draft, not auto-posted, per the standing X-automation hold)
- `content-pipeline/keyword-queue.json` — marked this keyword `published`
  via the same targeted string-replace approach as
  `scripts/generate-post.mjs` uses, to avoid reformatting the whole file
- `npm run build` — clean, 45 pages
- Committed and pushed directly to `main` (commit `bba39f3`); both
  `Deploy to GitHub Pages` and `Close post reminder on publish` Actions
  runs completed successfully.

Normal human-in-the-loop flow throughout (draft brought to a chat
session, reviewed and approved, then pipeline scripts run locally) — not
the unattended `auto-publish-trial`/`generate-post.mjs` path, which
remains closed per the 2026-08-29 entry below.

## 2026-09-13 — Published today's post: "Budgeting for Freelancers and Gig Workers"

### What was done
Wrote and published the next pending budgeting-pillar keyword from the
queue ("budgeting for freelancers and gig workers").

**First draft was US-centric — caught and rewritten before publishing.**
The initial pass leaned entirely on US mechanics (W-2 vs. 1099 framing,
IRS Schedule SE terminology, a worked self-employment-tax calculation at
15.3% of 92.35% of net earnings, the 2026 Social Security wage base).
User feedback: none of that means anything to a reader outside the US,
and the underlying tax/social-insurance infrastructure genuinely differs
by country, not just the numbers. Rewrote around the universal mechanic
instead — no employer to withhold tax or pay social contributions for
you — with the US self-employment tax, UK Class 2/4 National Insurance,
and generic EU self-employed social contributions each demoted to a
single-line example rather than the backbone of the post. The worked
example was changed from a specific SE-tax computation to a generic
holdback-percentage mechanic (28% of a $2,000 invoice → $560 held back,
$1,440 real spendable amount) that works the same regardless of which
country's rate you plug in — the post explicitly tells the reader to
confirm their own country's real combined rate rather than trusting any
number in the post. Same structural bones survived (worked example,
who-it's-for, common mistakes, cross-links) but "IRS," "Social
Security," "SE tax," and "1099" are gone from the body.

Cross-linked to `how-to-budget-on-an-irregular-income` (x2 — it's the
closest existing post, covering the income-timing side of freelance
budgeting while this one covers the tax/benefits-gap side) and
`how-to-make-a-budget-for-beginners` (for the "not for you" redirect,
since this post assumes the reader already knows they're self-employed).

**Pipeline run after approval:**
- `node scripts/generate-hero.mjs budgeting-for-freelancers-and-gig-workers`
  → `public/heroes/budgeting-for-freelancers-and-gig-workers.png`
- `node scripts/generate-pin.mjs budgeting-for-freelancers-and-gig-workers`
  → `public/pins/budgeting-for-freelancers-and-gig-workers.png`
- `node scripts/generate-x-drafts.mjs budgeting-for-freelancers-and-gig-workers`
  → added one section to `content-pipeline/x-drafts.md` (still just a
  copy-paste draft — not auto-posted, per the standing X-automation hold)
- `content-pipeline/keyword-queue.json` — marked this keyword `published`

This ran as the normal human-in-the-loop flow (draft brought to a chat
session, reviewed, revised once on the US-centricity issue, then
approved) — the unattended `auto-publish-trial` window closed back on
2026-08-29 and was never re-enabled, so this wasn't that path.

### Open items
- `QUEUE.md`'s "Published" table still isn't actually being kept in
  sync with `keyword-queue.json` (true for every prior post too, not
  just this one) — left as-is rather than inventing a new practice
  unilaterally; worth a decision on whether to start maintaining it or
  just remove the table.
- X draft for this post is written but not yet posted — needs a human
  to actually copy it into X with the pin image attached.
- Worth a pass over a couple of the *other* recent posts (the ones with
  quarterly-estimated-tax / IRS-specific sections, e.g.
  `how-to-budget-on-an-irregular-income`) to check whether the same
  US-centricity issue is sitting there too, now that it's been flagged
  once as a real pattern rather than a one-off.
  **Decision (same session, later):** leaving
  `how-to-budget-on-an-irregular-income` as-is for now rather than
  rewriting it — it's already published and indexed with its current
  (US-specific) framing. Instead, a **separate new post** covering the
  same irregular-income budgeting ground but written for a global
  audience (same treatment as this post's rewrite: universal mechanics,
  country-specific tax/withholding details demoted to brief examples)
  is needed as its own future queue item. Not added to
  `content-pipeline/keyword-queue.json` yet since it doesn't cleanly fit
  the one-keyword-one-post model (it's a global-audience companion to an
  existing post, not a new keyword) — flagging here so it isn't lost;
  decide the actual keyword/slug/cross-linking approach (companion post
  vs. rewrite-in-place vs. something else) in a future session.

## 2026-09-12 — Published today's post: "How UK Credit Scores Work: Experian vs Equifax vs TransUnion"

### What was done
Wrote and published the next pending credit-pillar keyword from the
queue. Full depth pass on the first write, same pattern as recent posts.
Credit pillar was next in strict queue order and also hadn't been
touched since 2026-08-24, so no diversity trade-off needed.

This one had a genuinely time-sensitive hook worth researching properly
rather than assuming stale bands: **Experian moved its UK score from a
0–999 to a 0–1,250 scale in a rollout that ran November–December 2025**
(confirmed directly from experian.co.uk's own "1250 score" page — Low
0–640, Fair 641–860, Good 861–1,000, Very Good 1,001–1,120, Excellent
1,121–1,250), and **TransUnion is in the middle of doing the same thing
right now** — its own current scale is 0–710, but a new 0–999 scale
starts rolling out "late September 2026" (i.e. essentially this week)
through June 2027, per Which?'s coverage of TransUnion's announcement.
Both agencies stated the rescaling doesn't change actual lending
eligibility, just the number/band a given risk assessment maps to.
Equifax's 0–1,000 scale (since April 2021) is unchanged and was the
easy one to confirm. Used `pinVisual: "table"` with a 3-row
Experian/Equifax/TransUnion range comparison — first credit-pillar post
to use a non-default visual, and a strong fit given the post is
literally a 3-way scale comparison.

Cross-linked to the existing credit-pillar posts (what-hurts-your-score,
credit-utilization-explained) for the FICO/US-focused mechanics that
still apply directionally even though this post is UK-specific — flagged
that distinction explicitly in the text rather than blurring the two
systems together.

Generated pin + hero, refreshed all 7 Pinterest feeds (28 approved
posts total, credit feed 3→4), added the X draft, confirmed a clean
`npm run build` (43 pages) and `depth-status` (25 done, this post
correctly not flagged pending). Marked the keyword `"published"` (20
pending → 19 pending).

### Open items
- Everything else in the queue still pending, same ~1/day cadence.
- Worth a quick sanity-check revisit in a few months once TransUnion's
  rescaling finishes rolling out (June 2027 per their own timeline) —
  the "current range (0–710)" column in this post's table will need
  updating to reflect the new scale as the sole current one once the
  transition is complete.
- Pin image and X draft generated/committed but not yet manually posted
  — same manual step as every prior post.

---



### What was done
Wrote and published the next pending budgeting keyword from the queue
("how to budget on an irregular income"). Full depth pass on the first
write (`depthReviewed: true`, `pinApproved: true` from the start), same
pattern as the last several posts. Also picked up pillar diversity for
free — the prior four published posts were investing-basics,
news-trends, saving, news-trends, so this was budgeting either way by
strict queue order.

Core framing: budget off the lowest realistic month (not the average,
not the best month), treat the buffer-building as a fixed cost until
it's funded, and re-budget every time money arrives rather than setting
a budget once — essentially zero-based budgeting applied to irregular
income instead of just expenses. Verified 2026 quarterly estimated tax
deadlines and the IRS safe-harbor thresholds via web search rather than
assuming prior-year dates, since the piece touches on self-employment
tax: **Q1 Apr 15, Q2 Jun 15, Q3 Sep 15, Q4 Jan 15 2027**; safe harbor is
the smaller of 90% of current-year tax or 100% of prior-year tax (110%
if prior-year AGI was over $150,000). Kept the tax section deliberately
short — the pending "budgeting for freelancers and gig workers" keyword
later in the queue is the natural place for a full tax/invoicing
workflow, so this post only covers what's needed for the budgeting
mechanic itself.

Cross-linked to the emergency-fund post (buffer sizing), high-yield
savings post (where to park the buffer), zero-based budgeting post (the
re-budgeting-every-time-money-arrives parallel), and — for readers who
land here but actually have steady income — the beginner budget and
50/30/20 posts. Used the default `pinVisual` (pillar icon) since no
recent budgeting post had used it (the three most recent budgeting
posts used table/flow/equation in that order — icon was the one still
fresh). Generated the pin and hero image, refreshed all 7 Pinterest
pillar feeds (27 approved posts total, up from 26; budgeting feed 3→4),
added the X draft, and confirmed a clean `npm run build` (42 pages) and
`content:depth-status` (24 done, correctly not flagging this one as
pending). Marked the keyword `"published"` in `keyword-queue.json` (21
pending → 20 pending).

### Open items
- Everything else in the queue still pending, same ~1/day cadence.
- Pin image and X draft are generated/committed but **not yet manually
  posted to Pinterest/X** — same manual step as every prior post; no
  credentials for either in this session.

---



### What was done
Wrote and published the next pending investing-basics keyword from the
queue ("TFSA vs RRSP: Canada's tax-advantaged accounts explained").
Full depth pass on the first write (`depthReviewed: true`, `pinApproved:
true` from the start), same pattern as the last several posts.

Researched current 2026 figures via web search rather than assuming
prior-year numbers, since both contribution limits change annually:
TFSA annual limit $7,000 (unchanged from 2025/2024, third year at this
threshold), $109,000 cumulative room since 2009; RRSP dollar cap
$33,810 for 2026 (up from $32,490 in 2025); Home Buyers' Plan
withdrawal limit $60,000 per person (raised from $35,000 in April
2024). Framed the post around the core tax-now-vs-tax-later mechanic
rather than just listing numbers, with a worked example comparing the
same $7,000 contribution through each account.

Initially drafted with `pillar: "saving"` by analogy to the UK ISA
post (same "country-specific tax-advantaged account" shape), then
corrected to `pillar: "investing-basics"` to match what
`keyword-queue.json` had already specified for this keyword — the
regenerated pin/hero art (growth-chart icon) fits an RRSP/TFSA
comparison better than the piggy-bank icon anyway. Left `pinVisual` at
its default (icon) rather than table/flow/equation, since the last few
posts in rotation had already used non-default visuals repeatedly —
per the schema's own "sparingly, not every post" guidance.

Cross-linked to the investing-with-little-money and index-funds posts
(what goes inside either account) and the emergency-fund post (for
readers using a TFSA as a flexible buffer rather than long-term
savings). Generated the pin and hero image, added the X draft (link-
in-reply, per the current X strategy), and confirmed a clean
`npm run build`. Marked the keyword `published` in
`keyword-queue.json` (22 pending → 21 pending).

### Open items
- Everything else in the queue still pending, same ~1/day cadence.
- Pin image and X draft are generated/committed but **not yet
  manually posted to Pinterest/X** — same manual step as every prior
  post; no credentials for either in this session.

---

## 2026-09-09 — Published today's post: "What a Government Shutdown Means for Your Paycheck"

### What was done
Wrote and published the next pending news-trends keyword from the queue
("what a government shutdown means for your paycheck"). Full depth pass
on the first write (`depthReviewed: true`, `pinApproved: true` from the
start), same pattern as the last several posts.

Verified current status via web search before writing rather than
assuming an active shutdown: 2026 has already had two (a 4-day lapse
Jan 31–Feb 3, and a Homeland Security-only lapse Feb 14–Apr 30, on top
of the record 43-day 2025–26 shutdown), but as of writing the
government is funded through **December 11, 2026** under a CR signed
in early September — no active lapse right now. Framed the post around
the durable mechanics (excepted vs. furloughed vs. contractor, the
Government Employee Fair Treatment Act's back-pay guarantee for
federal employees but not contractors) rather than a specific ongoing
crisis, with a dated freshness note pointing at live trackers for the
current status.

Cross-linked to the stock-market-volatility post (broader-economy
angle) and the emergency-fund post (the actual cash-flow-buffer
recommendation). Used `pinVisual: "flow"` (funding lapses → work stops
→ essential staff unpaid → back pay) to vary the pin layout — the
other three news-trends posts use icon (default), plain, and table,
so this was the one visual style in the schema this pillar hadn't
used yet. Generated the pin and hero image, refreshed all 7 Pinterest
pillar feeds (25 approved posts total, up from 24), added the X draft,
and confirmed a clean `npm run build`. Marked the keyword `"published"`
in `keyword-queue.json` (23 pending → 22 pending).

### Open items
- Everything else in the queue still pending, same ~1/day cadence.
- Redirect-error validation recheck, still due ~9/13-9/20 (unchanged).
- Pin image and X draft are generated/committed but **not yet manually
  posted to Pinterest/X** — that step is still manual per the site's
  posting workflow, not something this session has credentials for.

---

## 2026-09-08 (cont.) — GSC validation failures investigated: `www` outage confirmed as cause, redirect-error/page-with-redirect batches now Failed (not just pending)

### Context
User forwarded a GSC "Validation details" screenshot for a 4-URL sample
(`/blog/zero-based-budgeting-explained`, `https://www.moneymattersdaily.money/`,
`/blog/what-fed-rate-decisions-mean-for-you`, `http://moneymattersdaily.money/about`)
— validation started 8/24/26, **Failed: 9/5/26**, 4 pending / 4 failed.
Followed by a second screenshot: the full "Page indexing" overview
(last update 9/4/26) showing **"Redirect error" (7) and "Page with
redirect" (8) both now status Failed**, "Duplicate without
user-selected canonical" (1) still Started, "Discovered - currently
not indexed" (2) still Started, "Crawled - currently not indexed"
Passed/0.

The 4-URL sample's counts (4 failed) don't map cleanly onto either the
1-page duplicate-canonical bucket or exactly the 7/8 redirect buckets
alone, but 3 of the 4 (about, the two blog posts, submitted without
trailing slashes in the manual 08-19 Request Indexing batch per the
08-31 entry) are classic redirect-source URLs, and the 8-count on
"Page with redirect" matches this sample's total (4 pending + 4
failed = 8) closely enough that this sample is most likely drawn from
that bucket, not the duplicate-canonical one.

### Root cause, high confidence: the `www` DNS outage (8/31–9/6)
Checked the repo for code-level causes first (canonical tags, noindex
directives, missing images, content.config schema, robots.txt,
astro.config.mjs) — all clean, nothing new broken. Checked
GitHub's side via the Pages API — HTTPS cert approved for both apex
and `www`, `https_enforced: true`, latest deploy workflow green.

The redirect config itself (trailing-slash canonicalization,
http→https, www→apex) is and was correct throughout. But this
validation window (crawl attempts through 9/4–9/5) falls squarely
inside the `www` DNS outage documented in the 08-31/09-06 entries
above: the `www` CNAME record went missing from Namecheap DNS around
8/31 and wasn't confirmed restored until 9/6. Any validation crawl
that needed to follow a redirect through `www` (or hit
`www.moneymattersdaily.money` directly, as the homepage sample URL
does) during that window would have hit a real, genuine failure —
not a code bug, an actual outage. This is the most likely explanation
for why a batch that was "0 failed / 7 pending" as of the 09-06
same-day check has since flipped to Failed: the failure was probably
already baked in from crawl attempts earlier in the window, and
GSC's status just hadn't surfaced it yet at that check.

### Duplicate-canonical (1 page, Started) — separate, older issue, unaffected by DNS
The `.github.io`-duplicate-host client-side redirect (`BaseLayout.astro`,
commit `b36ac5e`, 8/31) is unrelated to the DNS outage and still in
place. This is a known-weaker signal for Google (client-side JS
redirects aren't treated as equivalent to a server-side 301 for
canonicalization purposes), compounded by the domain being very new
(registered 8/16). No further code fix identified — likely just needs
more time/trust to clear, independent of the `www` issue above.

### Update, same day — new validation started for all three
User clicked "Start new validation" in GSC for "Redirect error" and
"Page with redirect" (Page indexing overview screenshot confirms both
now show status **Started**, not Failed — "Duplicate without
user-selected canonical" also shows Started, likely just refreshed by
viewing the page rather than an explicit re-trigger). This is a clean
validation window with the `www` outage actually resolved beforehand,
so it's a fair test of whether the underlying fixes hold.

### Open items
- Recheck in ~1-2 weeks (~9/15-9/22) whether this validation round
  clears. If "Page with redirect" / "Redirect error" fail again with
  `www` confirmed healthy throughout, that would rule out the DNS
  outage as the (sole) cause and point back to something in the
  redirect chain itself — worth a fresh look at that point.
- Duplicate-canonical (1 page) still expected to take longer
  (domain-trust/time issue, not a fixable bug) — don't be alarmed if
  it's still Started/unresolved at the next check while the other two
  clear.
- Redirect-error validation recheck from the plain 09-06 entry above
  is fully superseded by this entry.

---

## 2026-09-08 — Homepage carousel: visitor-feedback fixes (size, loop, nav colors, count)

### What was done
A visitor left feedback on the site; this covers everything from that
round through to the final smooth result, across several commits
(`5014b45` → `9a33974`).

**Sizing (`5014b45`).** The "Browse recent articles" carousel was a
12-tile horizontal scroll-snap strip of narrow, tall portrait pin
crops (4.5rem wide, 1000:1500 aspect) — long lengthwise even though
each individual tile was narrow, and the crop made both image and
title hard to read. Rebuilt as a compact, full-width single-slide
carousel: one landscape-cropped thumbnail + full title per slide,
auto-advancing every 4.5s, with dot navigation, swipe support, pause
on hover/focus, and respecting `prefers-reduced-motion`. Later
(`c89cc9a`) sized up slightly per follow-up feedback (thumbnail
5.5×3.7rem → 7×4.7rem, more padding, bigger title text).

**Nav colors (`5014b45`).** Visitor asked why the 7 pillar-nav links
had different colors. Cause: the tiles were pulling `--tile-accent`
from `PILLAR_ACCENTS` in `visual-kit.mjs` — a 3-color palette (gold /
light-teal / mid-teal) built to vary generated Pinterest pin images,
cycled arbitrarily across 7 nav links, so it looked unintentional
rather than designed. User chose to unify to the single site brand
accent (`--accent`, #1c4a4a) instead of designing 7 distinct colors.
`PILLAR_ACCENTS` itself wasn't touched — still used correctly by
`generate-pin.mjs` / `generate-hero.mjs` for pin image variety.

**Loop, three passes.** The auto-advance needed to wrap from the last
slide back to the first without a visible rewind. Took three attempts
to get genuinely smooth:
1. `5014b45`/`df2f496` — clone-slide-then-snap: duplicate the first
   slide after the last (and vice versa), animate onto the clone
   normally, then instantly jump to the real slide once the clone is
   fully in view (visually identical, so in theory invisible). Still
   had a perceptible hitch on wraparound — likely a repaint/compositing
   artifact from swapping between two distinct-but-identical DOM/img
   elements, even though they looked the same.
2. `4c6df6e` — true DOM-node rotation instead: no clones at all. The
   slide that scrolls off is physically moved (the *same* node) to
   the other end of the track, and the transform resets to 0 in the
   same synchronous pass. Nothing is ever duplicated or swapped for a
   lookalike, so there's nothing to repaint on the reset — this is
   the technique production carousel libraries (Splide, Flickity)
   use. Fixed the hitch.
3. That surfaced a second, different bug: each successive slide
   landed a little further right ("drift"). Root cause:
   `translateX(-100%)`, a CSS percentage resolved against the flex
   track's own box, combined with per-item flex-basis sub-pixel
   rounding — a fraction-of-a-pixel mismatch that compounded over
   several loop cycles. `c89cc9a` switched to a JS-measured pixel
   value (`root.clientWidth`) recomputed on every step — fixed the
   drift, but `clientWidth` *rounds to a whole pixel*, while the flex
   layout underneath uses full sub-pixel precision, so the transition
   would animate smoothly to that slightly-off rounded endpoint and
   then the instant reset-to-0 right after would visibly *correct*
   the leftover fraction of a pixel — a distinct "quick snap right
   before it settles," reported as a follow-up. `9a33974` fixed that
   for good by measuring the actual sliding element's
   `getBoundingClientRect().width` (a float, not rounded) instead of
   the container's `clientWidth` — the exact same sub-pixel number
   the browser's layout already used, so there's nothing left to
   correct. Confirmed smooth by the user after this one.

**Post count (`c89cc9a`).** Carousel was hardcoded to 8 posts — an
arbitrary number from the original build, unrelated to the site
actually having 26 published posts (and growing ~1/day). Bumped to
12, still most-recent-by-`pubDate` (unchanged selection logic, so new
posts still auto-slot into the front on every build/deploy — no
manual step needed).

### Open item — traffic-based carousel selection
Idea floated: instead of "12 most recent," pick the 12 posts that
have actually gotten the most reader attention (page views), pulled
from GoatCounter (already live site-wide via the tracking script in
`BaseLayout.astro`, `mmd.goatcounter.com`) rather than the current
manual screenshot + written-summary process in
`content-pipeline/analytics/`.

Not implemented yet — deliberately parked, not forgotten. Two real
blockers before it's worth building:
1. **Traffic is currently too low to rank meaningfully.** Per the
   2026-09-06 snapshot, total site traffic was 44 visits over 22 days,
   with most individual posts sitting at 0–2 visits each. At that
   volume "most-viewed" is mostly noise (which single visitor happened
   to click what), not a real signal of reader interest — a
   traffic-ranked carousel right now could easily overfit to a
   coincidence and stop surfacing new posts fairly.
2. **No API wiring exists yet.** GoatCounter has a read API that could
   be queried at build time (e.g., a small script writing a
   `content-pipeline/top-pages.json` similar in spirit to
   `keyword-queue.json`, read by `index.astro`), with a sensible
   fallback (e.g., blend recency + views, or guarantee brand-new posts
   a few days of exposure regardless of view count so nothing never
   gets a chance to accumulate views in the first place). Would need
   an API token stored as a repo secret and a decision on refresh
   cadence (build-time fetch vs. a scheduled workflow like the
   existing publish/reminder ones).

Revisit once weekly traffic is high enough that the top posts are
consistently the same across snapshots (a real pattern, not noise) —
worth a quick check next time a `content-pipeline/analytics/` entry
is written.

---

## 2026-09-08 — Published today's post: "UK ISAs Explained: How Tax-Free Saving Works"

### What was done
Wrote and published the next pending keyword from the queue ("UK ISAs
explained: how tax-free saving works", saving pillar) — the first of
the 16 international keywords added on 2026-09-06 to actually ship.
Full depth pass on the first write (`depthReviewed: true`,
`pinApproved: true` from the start), same two-tier-skip pattern as the
last two posts.

Verified current UK ISA figures via web search before writing rather
than relying on training data, since allowance rules are set annually
and change with Budget announcements: £20,000 overall 2026/27
allowance (unchanged), £4,000 Lifetime ISA cap with 25% government
bonus, £9,000 Junior ISA allowance, and the Autumn 2025 Budget
announcement that the Cash ISA allowance for under-65s drops to
£12,000 from 6 April 2027 (65+ unaffected, overall £20,000 limit
unchanged). Cross-checked across multiple sources (SJP, NS&I, YBS,
Moneyfacts) before writing since this is YMYL content.

Cross-linked to the existing high-yield-savings and index-funds posts
for the Cash vs. Stocks-and-Shares ISA comparison. Generated the pin
(`pinVisual: "table"` — allowance amounts by ISA type) and hero image,
refreshed all 7 Pinterest pillar feeds, and added the X draft.
Marked the keyword `"published"` in `keyword-queue.json` (24 pending
→ 23 pending).

### Open items
- Everything else in the queue still pending, same ~1/day cadence.
- Redirect-error validation recheck, still due ~9/13-9/20 (unchanged).

---

## 2026-09-07 — Published today's post: "What Stock Market Volatility Means for Your Savings"

### What was done
Wrote and published the next pending news-trends keyword from the queue
("what stock market volatility means for your savings"). Full depth
pass on the first write (worked numeric example, who this is/isn't
for, common mistakes, sourced current data) rather than a shallow v1 —
`depthReviewed: true`, `pinApproved: true` from the start.

Grounded the post in current market data pulled at write time rather
than invented figures: VIX sitting in the low-to-mid 14s in early
September 2026 (near 2026 lows), versus a spike above 31 in late March
2026; S&P 500 up ~16% YTD and at record highs; noted the historical
seasonal pattern of VIX drifting higher from late August into October
regardless of underlying news. Cross-linked to the two existing
news-trends posts (fed rate decisions, inflation reports) and to the
emergency-fund post for the "money you need soon shouldn't be in
stocks" point.

Generated the matching pin (`pinVisual: "table"` — Calm/Normal/Elevated
VIX bands, to vary the pin layout rather than defaulting to the plain
title-only style the last news-trends post used) and hero image via
`pin:generate` / `hero:generate`, refreshed all 7 Pinterest pillar
feeds via `pinterest:feed`, and added the X draft via `x:drafts`.
Marked the keyword `"published"` in `keyword-queue.json` (25 pending →
24 pending).

### Open items
- Everything else in the queue still pending, same ~1/day cadence.
- Redirect-error validation recheck, still due ~9/13-9/20 (unchanged).

---

## 2026-09-06 (cont. 3) — Added 16 international keywords to the queue, interleaved with the existing 9 pending

### Context
Traffic mix is no longer US-only (Canada, Taiwan, France, Mexico all
showing up), and every published post so far assumes a US financial
system (BLS CPI, Fed rate decisions, 401k/Roth-style tax mechanics,
US-only banking apps). User asked to start folding in other countries
rather than staying US-only.

### Added (16 new keywords)
- **UK**: ISAs explained (saving), how UK credit scores work — Experian/
  Equifax/TransUnion (credit)
- **Canada**: TFSA vs RRSP (investing-basics), best budgeting apps for
  Canadians (app-comparisons)
- **Australia**: how superannuation works (investing-basics), best
  banking apps for Australians (app-comparisons)
- **EU (broad, not single-country)**: how ECB rate decisions affect
  your money, Eurozone inflation reports / reading the HICP (both
  news-trends)
- **Japan**: NISA program explained (investing-basics), managing money
  in Japan as an expat/remote worker (travel-finance)
- **India**: EPF vs PPF (saving), best apps for UPI/digital payments
  (app-comparisons)
- **China**: managing money — Alipay, WeChat Pay, digital banking
  basics (travel-finance)
- **Thailand**: digital nomad visa + money basics — banking, taxes,
  cost of living (travel-finance) — flagged by user specifically given
  Thailand's digital-nomad popularity
- **Latin America (broad)**: managing money as a digital nomad —
  banking and currency basics (travel-finance)
- **Africa (broad)**: mobile money — M-Pesa and digital banking basics
  (travel-finance)

Interleaved into the existing 9-item pending queue rather than
appended at the end, so international content starts showing up
immediately rather than after another 9 US-only posts. Queue is now
25 pending (up from 9), full order in
`content-pipeline/keyword-queue.json`.

### Notes for whoever writes these
- Broad-region posts (EU, Latin America, Africa) should stay
  intentionally general — don't invent country-specific numbers for a
  regional post.
- Country-specific posts (UK, Canada, Australia, Japan, India, China,
  Thailand) should name real, correct instruments/institutions (ISA,
  TFSA/RRSP, Superannuation, NISA, EPF/PPF, Alipay/WeChat Pay) and are
  exactly the kind of "current state" facts worth a quick search to
  verify before publishing, same bar as the CPI figures in the
  inflation-report post.
- Travel-finance pillar is carrying most of the new load (5 of the 16)
  since expat/nomad-specific money guides fit that pillar naturally —
  worth watching that pillar doesn't start feeling repetitive alongside
  the existing multi-currency-budgeting and tax-residency pending items.

### Open items
- Everything above still pending, will publish roughly 1/day per the
  existing cadence.
- Redirect-error validation recheck, still due ~9/13-9/20 (unchanged).

---

## 2026-09-06 (cont. 2) — Closed out both flagged checks: `www` DNS confirmed fixed, both Pinterest boards confirmed connected

### `www` DNS
Namecheap Advanced DNS screenshot confirms the `www` CNAME record is
present: `www` → `teredatrades.github.io`, Automatic TTL, alongside the
4 GitHub Pages A records on `@`. Whatever happened around 08-31 to make
it briefly disappear, it's correct now. (A same-session browser check
loaded the apex domain successfully and showed today's post live and
current — good general health signal, but tested the apex, not `www`
specifically, so the DNS record itself is the actual confirmation
here.)

### Pinterest board connections
Pinterest profile screenshot shows both flagged boards are, and
apparently always were, correctly connected:
- **News & Trends** — 2 pins, updated 10h ago. Matches the 2 approved
  news-trends posts exactly.
- **Travel & Nomad Finances** — 4 pins, updated 1d ago. Matches the 4
  approved travel-finance posts exactly.

Same pattern as the Investing Basics case from 08-26/08-31: the "no
board created yet" comments in `generate-pinterest-feed.mjs` are stale
leftovers from setup, not current state. **Both boards have been
working the whole time — no fix needed.**

### Housekeeping
`generate-pinterest-feed.mjs`'s `PILLAR_BOARDS` comments for
investing-basics, travel-finance, and news-trends are now confirmed
stale for all three entries. Worth deleting those comments outright
next time that file is touched, since they've caused two rounds of
unnecessary "is this board actually connected" investigation.

### Open items
- Redirect-error validation recheck, still due ~9/13-9/20 (unchanged).
- Ad-network application still on hold pending traffic (unchanged).
- Delete the stale `PILLAR_BOARDS` comments (minor, low priority).

---

## 2026-09-06 (cont.) — Confirmed pillar Pinterest feeds regenerate correctly; flagged two items that need a human check (not verifiable from this session)

### Confirmed: feed regeneration is not stale in practice
Ran `generate-pinterest-feed.mjs` locally to check the 08-31 "likely-
resolved-but-unconfirmed" note about feeds going stale after merge.
Result: all 7 pillar feeds regenerate correctly from current post
frontmatter — travel-finance went from the tracked repo copy's 1 item
to the correct 4, news-trends from 1 to the correct 2, matching every
`pinApproved: true` post in each pillar. Committed the regenerated
`public/pinterest-feed-*.xml` files so the repo's tracked copies match
current state (deploy.yml already regenerates these fresh on every
push regardless, per the 08-31 finding — this commit is just hygiene
so the repo isn't misleading if someone reads these files directly).
**This closes out the "likely-resolved-but-unconfirmed" item.**

### Flagged, can't verify from this session
1. **`www` DNS status** — the 08-31 entry left a queued Namecheap CNAME
   fix with no confirmation it was applied or that `www` resolves
   again. This sandbox's network is domain-allowlisted and can't reach
   `moneymattersdaily.money` directly (blocked at the egress proxy, not
   a real signal either way) — needs a direct browser check of
   `https://www.moneymattersdaily.money`.
2. **Travel-finance and News-trends Pinterest board connections** —
   `generate-pinterest-feed.mjs` still carries "no board created yet"
   comments for both (same stale-comment pattern the 08-31 entry found
   for Investing Basics, where the board turned out to already be
   connected but the comment was never updated). With 4 travel-finance
   and 2 news-trends posts now `pinApproved: true` and feeding correct
   XML, if either board's RSS connection was never actually set up in
   Pinterest, those pins have been silently not importing since
   08-19/08-27 respectively. No API access to Pinterest from here —
   needs a direct check of both boards' Settings > Bulk Create Pins
   connection status.

### Open items
- Confirm `www` resolves (human check).
- Confirm Travel & Nomad Finances and News & Trends boards are
  connected to their feed URLs in Pinterest (human check) — if not,
  connect them following the same steps as the 08-26 Investing Basics
  fix.
- Redirect-error validation recheck, still due ~9/13-9/20 (carried
  over from same-day entry above).
- Everything else carried over from 08-31 (ad-network application
  still on hold pending traffic, duplicate-pin cleanup confirmation).

---

## 2026-09-06 — Checked redirect-error validation status; still pending, no failures

### Context
Following up on the 08-31 GSC page-indexing close-out, which flagged
"Redirect error (7) + Page with redirect (6)" as expected to self-resolve
as Google reprocesses, on a 1-2 week timeline.

### Finding
GSC's "Redirect error" validation screenshot shows: validation started
8/24/26, **7 pending / 0 failed**, all 7 example URLs (contact, about,
50-30-20-budget-rule-explained, index-funds-explained-for-beginners,
how-much-emergency-fund, best-budgeting-apps-compared,
how-to-build-credit-from-scratch) still showing **last crawled: Aug 19,
2026** — i.e. Google hasn't recrawled any of these specific (incorrect,
non-trailing-slash) URLs since the original 08-19 manual Request
Indexing batch.

13 days have elapsed since validation started (8/24 → 9/06). Google's
own guidance puts redirect-error revalidation at up to ~2-4 weeks, so
this is on the slower end of normal but not yet a red flag — 0 failed
is the important number here, not the "last crawled" staleness.

### Also confirmed still healthy (code/infra side, no screenshot needed)
- GitHub Pages HTTPS cert: approved, covers both apex and `www`, valid
  through 2026-11-16.
- `robots.txt` correctly allows crawling, points to sitemap.
- `.github.io` duplicate-host client-side redirect (BaseLayout.astro)
  still in place.
- `generate-x-drafts.mjs` trailing-slash fix still in place — verified
  on this week's two new posts' generated X drafts.

### Open items
- Recheck this same validation view in another week (~9/13-9/20) — if
  still 7 pending with 0 failed and no crawl-date movement past that
  point, worth a closer look; if it clears or the "last crawled" dates
  move forward, this closes out.
- Everything else carried over from the 08-31 entry (Pinterest feed
  staleness reassessment, ad-network application still on hold, pillar
  boards duplicate-pin fix) still open.

---

## 2026-08-31 (latest, cont. 4) — Diagnosed duplicate pins on Investing Basics board; not a repo/feed bug

### Context
Teammate noticed duplicate pins on Pinterest — "Compound Interest
Explained Simply" showing 3x and "How to Start Investing With Little
Money" 2x on the profile grid. Investigated whether the repo/feed
generation was creating duplicates.

### Findings — repo side is clean
- `public/pins/` has exactly one PNG per post, no duplicate image files.
- Every `public/pinterest-feed-<pillar>.xml` lists each post exactly
  once, with a `guid` derived from the post slug only (not a date), so
  re-running `generate-pinterest-feed.mjs` can't change a post's GUID
  between builds.
- No post title appears in more than one pillar feed.
- The duplicates are isolated to the **Investing Basics** pillar only
  — nothing from Saving, Credit, or App Comparisons is duplicated.

### Root cause: Pinterest-side, not code
`PILLAR_BOARDS['investing-basics']` in `generate-pinterest-feed.mjs`
still carries the comment "no board created on Pinterest yet as of
this writing." NOTES.md history (2026-08-25 to 08-27) shows this board
sat disconnected across several sessions while people repeatedly
re-checked "why hasn't this pin shown up." There's no log entry
confirming when/how the board was finally connected, meaning it was
most likely connected directly in the Pinterest UI without being
logged here.

Pinterest's Bulk Create Pins import doesn't dedupe across a
disconnect/reconnect of the same feed — each reconnect re-imports
every item in the feed as a fresh pin regardless of GUID. With 3 items
in `pinterest-feed-investing-basics.xml` (compound-interest,
how-to-start-investing, index-funds), repeated reconnect attempts
during that troubleshooting window would produce exactly this pattern.

### Fix / for next time
- Manually delete the duplicate pins on the Investing Basics board on
  Pinterest (kept the one with real engagement).
- **Never disconnect/reconnect a board's RSS feed connection to
  "check" it** — this re-imports the whole feed as new pins. To check
  status, look at the board itself or fetch the feed URL directly
  (same guidance already in the 2026-08-25 "for next time" note above).

### Open items
- Confirm no other pillar board was disconnected/reconnected during
  troubleshooting (only Investing Basics confirmed affected so far).

---

## 2026-08-31 (latest, cont. 3) — `www` stopped resolving; DNS investigated with Claude (chat), root cause not fully determined

### Context
User reported `https://www.moneymattersdaily.money` times out in-browser
while the apex `https://moneymattersdaily.money` (no `www`) loads fine.
Checked in the same browser to rule out a local/cache issue.

### Investigation
Namecheap Advanced DNS screenshot for the domain shows only the 4 A
records on `@` (GitHub Pages IPs) and the Google site-verification TXT
record — **no CNAME record for `www` at all**. It isn't misconfigured,
it's simply missing.

Checked the repo for any earlier discussion of this (issues, commits,
NOTES) before assuming it was never set up correctly:
- NOTES.md's original 2026-08-17 setup entry documents the `www` CNAME
  as having been correctly created then (`www` → `teredatrades.github.io`),
  alongside the 4 A records.
- This morning's "traced the redirect-error count" session (~11:07 UTC,
  see entry above) independently re-verified via `GET /repos/.../pages`
  that `www` was still working — GitHub was auto-redirecting the
  www<->apex pair and the HTTPS cert covered both hostnames. So the
  record was present and functioning at least that recently.
- Re-ran that same Pages API check just now: HTTPS cert is still
  `"state": "approved"` covering both `moneymattersdaily.money` and
  `www.moneymattersdaily.money`. GitHub's side is fully intact — this
  confirms the break is Namecheap-DNS-only, not a GitHub Pages/cert
  problem.
- Searched full git history, all workflows, and all scripts for any
  Namecheap/DNS automation — none exists. DNS is managed entirely by
  hand in Namecheap's panel, so a record being edited/removed there
  leaves **no trace anywhere in this repo**, regardless of when it
  happened. `public/CNAME` (the GitHub Pages custom-domain file, a
  different thing from the Namecheap `www` DNS record) has been
  untouched since its creation on 2026-08-17 and only ever contained
  the apex domain — not a lead here.
- No GitHub Issue was ever opened about this specifically; the
  "discussion" being recalled was this NOTES.md log, not an Issue.

### Root cause: not determined
Best-supported timeline: the `www` CNAME existed and worked from setup
(08-17) through at least this morning (~11:07 UTC today). It was gone
by the time of this session. Cannot pin down who/when/why beyond that —
Namecheap's free tier has no host-record change/audit log, and nothing
in this repo touches DNS. Worth asking teammates directly whether anyone
touched Namecheap's Advanced DNS panel today.

### Fix (queued, not yet applied as of this entry)
Re-add in Namecheap Advanced DNS: `Type: CNAME`, `Host: www`,
`Value: teredatrades.github.io`. Since GitHub's cert already covers
`www`, this should resolve without any GitHub-side re-verification once
DNS propagates — just re-test `https://www.moneymattersdaily.money`
directly afterward.

### Open items
- Apply the CNAME fix above and confirm `www` loads.
- Ask teammates whether anyone edited Namecheap DNS today — the repo
  has no way to answer this.
- Everything else carried over from prior entries.

---

## 2026-08-31 (latest, cont. 2) — Teammate's "referring page" question led to one more real bug (JSON-LD trailing slash)

### Context
A teammate had picked up the Request Indexing cleanup from where an
earlier session left off (the 7 "Redirect error" pages from the 08-19
manual batch), and asked two questions about what they were seeing in
GSC: (1) some flagged pages show a "referring page" (another post
linking to them) and others say "None detected" — does that distinction
matter? (2) some pages also show "No referring sitemaps detected" /
sitemap-related messages — does that matter separately? They'd already
submitted Request Indexing on all 7, noting it commonly fails on the
first attempt and succeeds on a retry.

### Investigation: referring-page data turned out to be worth checking, not just cosmetic
Pulled up the two examples that *do* show a referring page (e.g.
`best-budgeting-apps-compared`, linked from 2 other posts) — both show
**"Last crawl: Aug 19, 2026"**, which is the exact day PR #13 (the
trailing-slash fix) shipped. Checked the related-posts widget that
generates those internal links: it already builds the correct
trailing-slash URL format today. So those referring-page links were
almost certainly captured by Google's crawler *before* that day's fix
went live, and it simply hasn't recrawled since — not a live bug, just
a stale snapshot. Confirms Request Indexing (forcing a fresh crawl) is
the right and sufficient fix for these.

That check of the related-posts/blog-post file is what surfaced a
second, still-live issue: every blog post's JSON-LD structured data
(`mainEntityOfPage.@id`) was building its own self-referencing URL as
`/blog/${post.id}` (no trailing slash) — inconsistent with the
canonical tag two lines below it on the same page, and unlike every
other dynamic URL builder in the codebase (related posts, pillar-page
post lists, homepage links), which already use the trailing-slash
form. Swept the rest of the codebase for the same pattern — this was
the only remaining instance. **Fixed** in `src/pages/blog/[slug].astro`
(commit `8589ef5`), verified via a full build that the JSON-LD now
matches the canonical URL exactly.

### Answers given to the teammate
- **Referring page vs. "None detected"**: doesn't change the fix.
  Pages with a referring page were discovered via an internal link
  (link format now fixed, see above); pages with "None detected" were
  discovered via the manual 08-19 GSC submission instead. Different
  discovery path, same root cause (bad trailing-slash link somewhere
  upstream of the fix), same solution (Request Indexing / recrawl).
- **"No referring sitemaps detected" / sitemap processing messages**:
  no action needed. Spot-checked `index-funds-explained-for-beginners`
  directly in the built sitemap — present, correctly slashed. These
  messages just reflect what Google saw as of its last crawl (still
  pre-08-19-fix for these URLs); it'll pick the sitemap association up
  on its next pass.
- **Request Indexing failing once then succeeding on retry**: known
  GSC quirk (transient server-side hiccup / soft rate-limit on
  Google's end, not caused by anything in this repo). Retrying is the
  correct response — no fix needed here either.

### Net result of this session
Three real bugs found and fixed today: the `github.io` duplicate-canonical
redirect (see "cont." entries above), the thin-content pillar pages, and
now this JSON-LD trailing-slash inconsistency. All three pushed to
`main`. The remaining GSC "not indexed" items (redirect errors, pages
with redirect, the one "Discovered - currently not indexed" page) are
all expected to self-resolve as Google reprocesses/recrawls — nothing
else identified as a live bug in this review.

## 2026-08-31 (latest) — Closed out the GSC page-indexing review: identified the last item, no fix needed

### Context
Got the screenshot for the remaining "Discovered - currently not
indexed" page (1 affected): `https://moneymattersdaily.money/blog/how-much-emergency-fund/`,
**last crawled: N/A**.

### Assessment: not a bug, no action needed
"Last crawled: N/A" means Google hasn't crawled this exact (correct,
trailing-slash) URL at all yet — this is plain crawl-budget
prioritization on a brand-new site, not a quality judgment like the
pillar-page issue was. It also connects back to the very first
screenshot: `how-much-emergency-fund` (no trailing slash) was one of
the 7 "Redirect error" examples from the 08-19 manual Request Indexing
batch. Google's crawler has been spending attention on the *wrong*
(non-slash) URL for this specific post and hasn't reached the correct
canonical one yet. Expected to resolve on its own alongside the
redirect-error reprocessing already in progress — no separate fix.

### Session wrap-up: full 08-31 GSC review, all 5 non-indexed reasons now accounted for
1. Redirect error (7) + Page with redirect (6) — traced to the 08-19
   manual non-trailing-slash Request Indexing batch (about/contact/
   disclaimer + most posts) plus the X-drafts trailing-slash bug (fixed
   this session). Self-resolves as Google reprocesses.
2. Duplicate without user-selected canonical (1) — real bug: GitHub
   Pages' default `teredatrades.github.io/MoneyMattersDaily/` URL was
   serving the same content in parallel with no redirect. Fixed with a
   client-side hostname redirect in `BaseLayout.astro`.
3. Crawled - currently not indexed (2: budgeting, saving pillar pages)
   — real bug: thin, near-duplicate pillar-page template couldn't clear
   Google's bar on high-competition head terms. Fixed with unique intro
   copy + meta descriptions across all 7 pillars.
4. Discovered - currently not indexed (1: how-much-emergency-fund) —
   not a bug, just crawl-budget prioritization tangled up with the same
   redirect-error post. No action.

### Open items
- Confirm all of the above actually clear in GSC — takes 1-2 weeks to
  reprocess; check back rather than expecting immediate movement.
- Everything else carried over from prior entries (Pinterest feed
  staleness reassessment, ad-network application still on hold) still
  open.

---

## 2026-08-31 (latest) — Found and fixed the "Crawled - currently not indexed" cause (thin, near-duplicate pillar pages)

### Context
Continuing the GSC page-indexing review. User screenshotted the
"Crawled - currently not indexed" drilldown: exactly 2 affected pages,
`/budgeting/` and `/saving/` — first detected 8/22/26, which lines up
with the 08-22 session's manual Request Indexing submission for those
two pillar pages specifically (credit, investing-basics, and
app-comparisons had already indexed naturally by then).

### Root cause
`src/pages/[pillar].astro` was a bare template for all seven pillars: an
H1, a plain `<ul>` of post links, and a meta description that only
swapped one word across all seven pages
(`"${label} guides on MoneyMattersDaily."`). Thin, near-duplicate
boilerplate like that clears Google's indexing bar much more easily on
a narrow, low-competition pillar (credit, investing-basics,
app-comparisons) than on a broad, high-competition head term
(budgeting, saving) — matching exactly which two got flagged.

### Fixed
Added real, distinct copy for all seven pillars (not just the two
flagged, since travel-finance/news-trends have only 1 post each right
now and would hit the same issue as they're checked later):
- `PILLAR_META_DESCRIPTIONS` — unique meta/OG/Twitter description per pillar
- `PILLAR_INTROS` — unique 2-3 sentence on-page intro paragraph per pillar,
  matching the plain-language/no-jargon tone from `about.astro`

Verified in a full local build (32 pages) that each pillar's rendered
meta description and on-page intro are actually distinct. Committed and
pushed directly to `main`.

### Open items
- Confirm this clears the "Crawled - not indexed" flag in GSC — takes
  time to reprocess.
- Didn't get a screenshot of the "Discovered - currently not indexed"
  (1 page) drilldown yet — that one's usually just crawl-budget
  prioritization on a new site rather than a real issue, but worth
  checking the actual URL before assuming.

---

## 2026-08-31 (even later) — Traced the redirect-error count past X posts; found and fixed the real duplicate-canonical source

### Context
User pushed back on the previous entry's implied X-posts-as-sole-cause
theory: only 3 X posts exist live, nowhere near enough to produce 13
redirect-flagged pages on their own. Went back and traced every
URL-generating path in the repo instead of extending that theory.

### Redirect errors (7) + page-with-redirect (6): mostly pre-existing, not new
Checked every hardcoded/generated `moneymattersdaily.money` URL in the
codebase (nav/footer links, `generate-sitemap.mjs`,
`generate-pinterest-feed.mjs`, `generate-x-drafts.mjs`, contact.astro) —
all consistently emit the trailing-slash form already (fixed across PR #13
on 08-19 and the X-drafts fix earlier today). Re-read the 08-19 NOTES
entry closely: that session's user manually typed non-trailing-slash URLs
into GSC's Request Indexing tool for **about, contact, disclaimer, and
most of the post list** — before the trailing-slash fix even existed.
That single batch, not the 3 X posts, plausibly accounts for the bulk of
the 13 (it explains /about and /contact specifically, which no X post
ever linked to). Google queued exactly those URLs and is still working
through re-crawling/redirect-following them. No further code fix needed
here — self-resolves as Google reprocesses.

### Real, previously-unaddressed bug found: "Duplicate without user-selected canonical"
GitHub Pages keeps serving this exact build at the default project URL
(`teredatrades.github.io/MoneyMattersDaily/...`) in parallel with the
custom domain — confirmed via GitHub's own docs and community threads:
unlike the www<->apex pair (which GitHub *does* auto-redirect, confirmed
via `GET /repos/.../pages` API showing the HTTPS cert covers both
`moneymattersdaily.money` and `www.moneymattersdaily.money`), the default
`<org>.github.io/<repo>` URL is never redirected away once a custom
domain is added — it just keeps working, serving byte-identical content.
Every page already has a correct `rel=canonical` pointing at the custom
domain, but on a domain this new (registered 08-16) Google hasn't built
enough trust to reliably prefer a self-declared canonical over a host it
found the content on directly — which is exactly what "Duplicate without
user-selected canonical" describes.

### Fixed
`src/layouts/BaseLayout.astro` — added a client-side hostname check as
the first thing in `<head>`: any visit via a `*.github.io` host hard-
redirects (`location.replace`) to the same path on
`moneymattersdaily.money`. Can't do this server-side (fully static site,
no per-host headers/redirects available on GitHub Pages), so this is the
standard workaround for this exact problem. Verified in a full local
build (32 pages) that the script is present in every page's built HTML.
Committed and pushed directly to `main` (no open PR blocking it).

### Open items
- Confirm this actually clears the duplicate-canonical flag in GSC —
  takes time to reprocess, check back in a week or two alongside the
  redirect-error validation already in progress.
- Everything else carried over from the prior entry (Pinterest feed
  staleness, 2 remaining low-priority non-indexed reasons) still open.

---

## 2026-08-31 (later still) — GSC page-indexing review: found and fixed a real source of bad backlinks (missing trailing slash in X drafts)

### What we did
User shared a GSC "Page indexing" screenshot (moneymattersdaily.money
domain property, last updated 8/21/26): 27 indexed, 17 not indexed.
Breakdown of the 17: 7 "Redirect error" + 6 "Page with redirect" (both
source: Website, validation: Started) — 13 of 17, the large majority —
plus 2 "Crawled - currently not indexed", 1 "Discovered - currently not
indexed" (both Google systems, Not Started), 1 "Duplicate without
user-selected canonical" (Website, Not Started). Saved the screenshot to
`content-pipeline/analytics/2026-08-31-gsc-page-indexing.png`.

Traced the 13 redirect-related pages instead of guessing. `astro.config.mjs`
sets `trailingSlash: 'always'` (fixed in an earlier session per its own
comment), and `BaseLayout.astro`'s canonical tag, `generate-sitemap.mjs`,
and `generate-pinterest-feed.mjs` are all consistent with that — every
internal link, canonical URL, and Pinterest feed URL ends in `/`. But
`scripts/generate-x-drafts.mjs` was building post links as
`${SITE}/blog/${slug}` — **no trailing slash** — for every one of the 19
posts drafted so far. Those drafts are the copy-paste text the user
manually posts to X, so any of them actually posted became a real
external backlink pointing at the non-canonical URL, which the site then
redirects — exactly the "Redirect error"/"Page with redirect" pattern
GSC is reporting, and roughly the right count (13 flagged, up to 19
possible offending links).

### Fixed
- `scripts/generate-x-drafts.mjs`: added the trailing slash to match
  every other URL-generating script in the repo.
- Force-regenerated `content-pipeline/x-drafts.md` for all 19 existing
  posts so already-drafted (but not-yet-tweeted) links are corrected
  too. Diffed before/after to confirm only URLs changed (one post's
  tweet copy also picked up a wording refresh reflecting that post's
  current description — not a regression, the source content had
  moved on since that draft was first generated).
- Can't retroactively fix links already posted to X — those tweets, if
  any, still point at the non-slash URL and will keep re-registering as
  redirect backlinks until Google reprocesses them, which it should do
  on its own once it stops finding fresh instances of the bad link
  going forward.

### Not investigated this session
- The other 4 non-indexed pages ("Crawled/Discovered - currently not
  indexed" x3, "Duplicate without user-selected canonical" x1) — small
  counts, Google-side/normal-for-a-new-site reasons, lower priority
  than the 13.
- Whether the 7 "Redirect error" vs 6 "Page with redirect" split maps
  to anything beyond "some of these got further along in Google's own
  redirect-following than others" — not chased down, doesn't change the
  fix.
- Both reasons show validation "Started" already in the screenshot,
  meaning GSC was already mid-revalidation on something before this
  session — unclear what triggered that or whether it was a manual
  "Validate fix" click; worth asking the user next time this comes up.

### Also: shelved the auto-publish trial per user request
User asked to pause/shelve the auto-publish trial line of work for now.
Not pursuing further; the unconfirmed `ANTHROPIC_API_KEY` secret
question is no longer worth chasing (see Open items).

### Open items
- Confirm the trailing-slash fix actually resolves the redirect-flagged
  pages — GSC validation takes time; check back on the Page indexing
  report in a week or two rather than expecting an immediate change.
- Confirm the Pinterest-feed-staleness reassessment from earlier today
  (still unconfirmed — see that entry).
- The 4 smaller non-indexed reasons above — low priority, revisit if
  they don't clear on their own as the site accumulates more indexed
  pages and backlinks.
- No ad network application submitted yet — still on hold on traffic
  grounds.
- Auto-publish trial — shelved, not being pursued for now.

---

## 2026-08-31 (still later) — Fixed x-draft's rebase failure; re-checked the "stale Pinterest feed" item and it's likely a non-issue

### Fixed: x-draft.yml / pin-preview.yml "Pull latest before committing" step
Root cause confirmed by re-reading both workflows side by side (couldn't
pull the actual job log — same blob-storage-host-outside-allowlist
limitation logged repeatedly since 2026-08-27): "Generate draft(s) for
new posts" / "Generate pin image(s)+hero image(s)" leave the working tree
dirty (uncommitted) before the "Pull latest before committing" step runs
a plain `git pull --rebase`, which refuses to rebase over uncommitted
changes. `pin-preview.yml` happened to run first both times we've
watched it, so there was nothing to rebase against yet and the dirty
tree never mattered; `x-draft.yml` ran second on this session's PR and
hit it. Fixed both workflows by adding `--autostash` to the pull command
(stashes the generated-but-uncommitted file, rebases, reapplies it) —
applied to `pin-preview.yml` too, preventively, since it has the same
generate-then-pull ordering and would hit the identical failure the day
it runs second. Pushed directly to `main` (workflow-only change, no blog
content). Will confirm clean on the next post's PR.

### Re-examined: "Pinterest feed goes stale after merge"
Traced the actual deploy path instead of just looking at the checked-in
`public/pinterest-feed-*.xml` files. `deploy.yml` triggers on every push
to `main` (confirmed via the Actions API: it ran and succeeded after
every recent merge, including both of today's), does a fresh checkout,
and runs `npm run build` — whose `prebuild` step is exactly
`generate-pinterest-feed.mjs`, regenerating all seven feed files from
the current `src/content/blog` + `pinApproved` flags *before* `astro
build` copies `public/` into `dist/` for deployment. So the **live**
feed at moneymattersdaily.money/pinterest-feed-*.xml should already be
current after every single merge, regardless of what's committed in the
repo's own `public/*.xml` copies. What actually goes stale is only the
git-tracked copy of those files (cosmetic — a diff nobody needs to look
at, not a functional problem) — not what Pinterest's RSS reader
actually fetches. Couldn't directly fetch the live XML to confirm from
here (domain isn't indexed/reachable via available tools yet), so this
is a strong inference from the CI evidence, not a hands-on confirmation
— worth a 30-second manual check (open the live feed URL, or watch
whether best-debt-payoff-apps-compared and best-ways-to-automate-your-
savings show up on their boards within ~24h of today's deploys) before
fully closing this out.

### Open items
- Confirm the Pinterest-feed-staleness reassessment above by checking
  the live feed URL or watching for today's two posts to pin on
  schedule — if confirmed, this item can close for good; if the pins
  don't show up, the actual bug is somewhere else and this write-up is
  wrong.
- GSC submission status for pillar pages — user believes this was
  already done; couldn't confirm via search (domain not turning up in
  results yet, which isn't conclusive either way) — worth a direct look
  at Search Console's Coverage/Pages report rather than guessing from
  outside.
- No ad network application submitted yet — still correctly on hold;
  traffic (31 visits/16 days, 1 Google + 1 Pinterest referral) isn't
  enough to compare networks on yet.
- Auto-publish trial — shelved per user request 2026-08-31. Not
  revisiting for now; whether `ANTHROPIC_API_KEY` was ever added as a
  repo secret is no longer worth chasing down.

---

## 2026-08-31 (later) — Logged first traffic snapshot; too early for ad network decisions

### What we did
User shared a GoatCounter screenshot covering 2026-08-15 to 2026-08-31
(16 days): 31 total visits, only 1 Google-referred and 1 Pinterest-referred
visit in that window, 61% direct/unknown referrer, and a 48% Ethiopia /
39% US location split. Saved the screenshot and a written summary to
`content-pipeline/analytics/2026-08-31-goatcounter-traffic.png` and
`2026-08-31-traffic-summary.md` for future reference.

### Read
Organic search and Pinterest aren't sending meaningful traffic yet (one
visit each over 16 days) — expected this early, with the site newly
indexed and Pinterest's own board/pin backlog still catching up. Not
enough volume yet to compare ad network RPM/fill-rate against each
other, so no network application makes sense purely on the traffic data
yet. Adsterra/PropellerAds/Infolinks have low or no minimum-traffic bar
and could technically be applied to now if the goal is just to get pixel
tags live and start collecting whatever trickle of impression data
exists; Media.net wants real volume (and leans US/UK/CA) before approval
is likely, so that one's still a "wait and reassess" candidate.

### Open items (carried over + new)
- No ad network application submitted yet — revisit once there's a
  months-long trend of organic/Pinterest traffic to look at, not just
  this one snapshot.
- Pillar pages in GSC still not checked/submitted (carried over — this
  would likely be the highest-leverage next step for actually growing
  the Google referral number above 1).
- x-draft.yml's rebase-step failure and Pinterest feed staleness after
  merge — still open (carried over from earlier today).

---



### What we did
- Next pending keyword: "best debt payoff apps compared" (app-comparisons
  pillar). Covers Undebt.it (free, manual, no bank sync), YNAB
  (budgeting-first, debt as a symptom of not tracking spending), Debt
  Payoff Planner (dedicated mobile countdown), Rocket Money (not a payoff
  app — a subscription/bill leak-finder to pair with one), and Empower
  (free all-in-one dashboard with debt as one feature among several).
  Checked current pricing via web search rather than relying on
  training-data figures, same as the investing-apps post.
- Followed the normal `post/<slug>` branch + PR flow (PR #35).
  `pinApproved`/`depthReviewed` left at schema defaults for human review.
  Marked the keyword `published` via a single targeted string replace,
  confirmed as a one-line diff.
- `npm run build` succeeds and the new route generates. Running it
  locally also picked up `public/pinterest-feed-saving.xml`, which had
  gone stale after PR #33 merged (same drift pattern as the
  app-comparisons feed on 2026-08-30) — included as a side effect of
  this session's build, not a separate fix.

### Confirmed: PR #34's concurrency-group fix for pin-preview/x-draft works
Watched both workflows on this PR directly: `pin-preview.yml` ran to
completion first, `x-draft.yml` then started only after — the shared
`concurrency` group serialized them as intended, no non-fast-forward
push rejection this time.

### Found: x-draft.yml's "Pull latest before committing" step fails independently
`x-draft.yml` still failed on this PR, but not from the race — its
"Generate draft(s) for new posts" step succeeded, then "Pull latest
before committing" (`git pull --rebase origin <branch>`) failed right
after, before anything was committed. Couldn't confirm the exact git
error (log host is outside the network allowlist, same limitation
logged 2026-08-27/08-30). Best guess: the generate step leaves
`content-pipeline/x-drafts.md` modified-but-uncommitted in the working
tree, and `git pull --rebase` refuses to rebase over local uncommitted
changes — which would make this fail on every PR going forward,
independent of whether there's anything new to actually pull. Worked
around it this session by running `node scripts/generate-x-drafts.mjs
--all` locally (after rebasing onto pin-preview's already-pushed
commit) and pushing directly, same pattern as the earlier pin/hero
workaround.

### Open items
- PR #35 needs review/merge (post, pin, hero, x-draft all ready; pin was
  generated by CI, x-draft was committed manually due to the failure
  above).
- x-draft.yml's rebase-step failure — not fixed, will likely recur on
  the next post's PR until the workflow either commits its own working-
  tree changes before pulling, or drops the redundant pull now that the
  concurrency group already prevents the original race.
- Pinterest feed staleness after merge (carried over from 2026-08-30) —
  still not fixed at the CI level; a post-merge workflow to rebuild is
  still the likely fix.
- Whether `ANTHROPIC_API_KEY` was ever added as a repo secret for the
  now-expired auto-publish trial — still unconfirmed (carried over).
- Pillar pages in GSC still not checked/submitted (carried over).

---

## 2026-08-30 — Wrote "Best Ways to Automate Your Savings"; found a CI race condition and a stale Pinterest feed

### What we did
- Next pending keyword: "best ways to automate your savings" (saving
  pillar). Covers direct deposit splits, recurring transfers, and
  round-ups as three distinct methods (not interchangeable), the order
  to set them up in (transfer first to test the amount, then split,
  then round-ups on top), and a worked $50/month → $600/yr example.
  `pinVisual: "flow"` (Get paid → Split off savings → Transfer clears →
  Balance grows, untouched).
- Followed the normal `post/<slug>` branch + PR flow (PR #33).
  `pinApproved`/`depthReviewed` left at schema defaults for human
  review. Marked the keyword `published` via a single targeted string
  replace, confirmed as a one-line diff. `npm run build` succeeds and
  the new route generates.
- Auto-publish trial (2026-08-27–2026-08-29) is now past its
  `expiresAt` — self-reverted to reminder-only as designed, no manual
  step needed. All three scheduled runs during the window failed
  (`generate-and-publish` job failing at the "Generate today's post"
  step); couldn't pull the raw Actions log to confirm the exact cause
  (log host is outside the network allowlist), but the script has no
  guard around a missing `ANTHROPIC_API_KEY`, and listing repo secrets
  via the API 403s for a repo-scoped PAT (same limitation logged
  2026-08-27) — so it's unconfirmed, not just unlikely, whether the
  secret was ever actually added. The trial produced no usable output
  either way; the "should this be automated" question is still open.

### Found: pin-preview and x-draft workflows race on the same branch
Both `.github/workflows/pin-preview.yml` and `.github/workflows/x-draft.yml`
trigger on the same `pull_request` event (`paths: src/content/blog/**.md`),
checkout the same PR branch, and each independently commit-and-push their
generated output back to it. When both fire together, whichever finishes
last gets a non-fast-forward push rejection — happened here: x-draft's
commit landed first, pin-preview's "Commit generated pins + heroes" step
failed. Worked around it this time by running `node scripts/generate-pin.mjs`
and `generate-hero.mjs` locally and pushing directly rather than retrying
CI (a repo-scoped PAT can't call the rerun-failed-jobs API — 403). Not
fixed at the workflow level yet — a real fix would serialize the two jobs
or have one `git pull --rebase` before pushing.

### Found: per-pillar Pinterest feed files go stale after merge
`public/pinterest-feed-app-comparisons.xml` on `main` was missing the
"Best Free Investing Apps Compared" post entirely, despite it being
merged and `pinApproved: true` since 2026-08-27. The feed only
regenerates via the `prebuild` script (`generate-pinterest-feed.mjs`),
which runs on `npm run build` — nothing in CI re-runs a build (and thus
the feed) after a PR merges to `main`, so a pillar's feed silently
drifts out of date until someone happens to build locally. Fixed this
one file as a side effect of running `npm run build` locally to verify
this session's post (included in the pin/hero commit on PR #33) — but
the underlying gap is unfixed and will recur for every pillar on every
future merge until something rebuilds on merge.

### Open items
- PR #33 needs review/merge (post, pin, hero all ready; pin/hero were
  committed manually due to the CI race above, not by the workflow).
- CI race between pin-preview.yml and x-draft.yml — not fixed, will
  recur on the next post's PR.
- Pinterest feed staleness after merge — not fixed; worth either a
  post-merge workflow that runs `npm run build`/`pinterest:feed`, or
  checking the other pillar feeds for the same drift.
- Whether `ANTHROPIC_API_KEY` was ever added as a repo secret for the
  auto-publish trial — still unconfirmed; window is now closed either
  way.
- Pillar pages in GSC still not checked/submitted (carried over).

---

## 2026-08-27 (later) — Wrote "Best Free Investing Apps Compared"; skipped the auto-publish trial for today

### What we did
- User chose to write today's post manually rather than wait for the
  auto-publish trial's 14:00 UTC cron (checked first: `ANTHROPIC_API_KEY`
  secret status couldn't be confirmed via the API — repo-scoped PAT gets a
  403 listing secrets — so this was also a hedge against the trial silently
  failing today).
- Took the next pending keyword: "best free investing apps compared"
  (app-comparisons pillar). Compares Fidelity, Robinhood, Charles Schwab,
  Acorns, and SoFi Invest on cost/good-fit/downside, following the same
  structure as `best-budgeting-apps-compared.md` (the established
  app-comparisons format) rather than the worked-example depth template
  used for explainer posts — a comparison post doesn't have numeric claims
  to work through the same way.
- Checked current app pricing/features via web search before writing
  (Fidelity/Schwab $0 min + commissions, Robinhood Gold ~$5/mo,
  Acorns' flat $3–12/mo tiers, SoFi Invest bundled with banking) rather
  than relying on training-data figures, since broker pricing changes.
- Followed the normal `post/<slug>` branch + PR flow (PR #30) — did not
  repeat the direct-to-main shortcut from 2026-08-25. `pinApproved` and
  `depthReviewed` left at their schema defaults (`false`) for human review
  via the PR's auto-generated pin/hero previews, rather than being set
  directly.
- Marked the keyword `published` via a single targeted string replace on
  `content-pipeline/keyword-queue.json` (not a JSON round-trip) — confirmed
  the diff was exactly one line before pushing.
- Confirmed `npm run build` succeeds and the new route generates before
  pushing.

### Open items
- PR #30 needs review/merge; check the bot-generated pin image once
  `pin-preview.yml` runs on it.
- Still unconfirmed: whether `ANTHROPIC_API_KEY` was added as a repo
  secret for the auto-publish trial (window still open through
  2026-08-29) — worth checking directly on GitHub, not just via API.
- Pillar pages in GSC still not checked/submitted (carried over).
- Investing Basics Pinterest board still not created/connected (carried over).

---

## 2026-08-27 — Auto-publish trial: fully unattended write+publish, time-boxed to 2 days

### What this is
User explicitly requested "fully unattended" posting — no human review before
a post goes live — after being offered a scoped-down alternative (pre-write
and review a queue, then auto-publish from it on schedule) and choosing the
fuller version instead, deliberately limited to "a couple of days only."

This directly overrides the standing caution repeated across many earlier
entries in this file (2026-08-19 "Daily post reminder" entry, and "Auto-publish
scheduling still doesn't exist" carried as an open item for over a week) —
full auto-generation was treated as something requiring real discussion
specifically because an earlier version of this site "felt AI-generated" and
the fix was editorial judgment (specificity, varied structure, an actual point
of view), not a tooling fix. That reasoning doesn't change here — this is a
knowing, explicit, time-boxed exception, not a reversal of the standing
decision.

### What was built
- `content-pipeline/auto-publish-trial.json` — `enabled: true`,
  `startedAt: 2026-08-27`, `expiresAt: 2026-08-29`. The workflow reads this
  file on every run; once today's date passes `expiresAt`, the job no-ops and
  the site silently reverts to reminder-only (`daily-post-reminder.yml`) —
  no manual step needed to turn it back off.
- `scripts/generate-post.mjs` — pulls the next `pending` keyword from
  `content-pipeline/keyword-queue.json`, calls the Anthropic API with a system
  prompt built from this project's own established editorial bar (clear
  answer up front, worked numeric example, who-this-is-for/not-for, common
  mistakes, sourced figures, varied structure, an actual point of view, no
  AI-blog boilerplate), writes the post directly to `src/content/blog/`, and
  sets `pinApproved: true` / `depthReviewed: true` directly in frontmatter
  since there's no human left in the loop to flip them. Updates the queue
  entry to `published` via a **targeted string replace**, not a JSON
  round-trip — deliberately avoiding the exact indentation-reformatting
  mistake logged in the 2026-08-26 entry above.
- `.github/workflows/auto-publish-trial.yml` — daily cron (same 14:00 UTC
  slot as the existing reminder), checks the trial-window file first, then:
  generate post → `npm run build` (verifies it actually compiles before
  anything is committed) → generate pin + hero images → generate X draft
  text (still not auto-posted to X, unchanged from standing policy) → commit
  and push **directly to `main`**, skipping the PR review step every other
  post has gone through.

### Known, accepted risk — flagged, not solved
No independent fact-check or math-verification step exists in this pipeline.
Prior sessions caught real numeric errors by hand before publishing (see the
2026-08-26 entry: an early-vs-late-investor example was off by about $7k
before being caught and corrected in Python). This trial has no equivalent
safety net — the model is instructed to only state figures it's confident
about and to describe ranges/mechanisms instead of inventing precise ones
where unsure, but that's a prompting mitigation, not a verification step.
Accepted as a known trade-off for this specific 2-day trial, not resolved.

### What still requires manual action
`ANTHROPIC_API_KEY` must be added as a repository secret
(Settings → Secrets and variables → Actions) before this workflow can
actually run — not something a repo-scoped PAT can do on the user's behalf.
Nothing publishes until that's added.

### Open items
- Confirm `ANTHROPIC_API_KEY` secret has been added.
- After 2026-08-29: confirm the trial window actually stopped runs (check
  Actions history), and decide whether to delete
  `auto-publish-trial.yml`/`generate-post.mjs` entirely or leave them dormant
  for a possible future trial.
- If posts from this window read noticeably worse than the hand-reviewed
  backlog, worth logging that concretely here — it's the actual evidence
  this project has been missing in the ongoing "should this be automated"
  discussion.
- Pillar pages in GSC still not checked/submitted (carried over).
- Investing Basics Pinterest board still not created/connected (carried over).

---

## 2026-08-26 — Wrote "Compound Interest Explained Simply"; investigated pin-not-showing report (resolved) and found a real gap (open)

### What we did
- Next pending item in `content-pipeline/keyword-queue.json` was "compound
  interest explained simply" (investing-basics pillar). Written with the
  depth treatment applied from the start (worked numeric examples, common
  mistakes, who-this-is-for), rather than as a later retrofit pass.
  Covers the A = P(1 + r/n)^(nt) formula, why compounding frequency
  matters far less than rate/time once the rate is fixed, and an
  early-vs-late investor worked example. The early-vs-late numbers were
  computed in Python before publishing (verified precisely: Investor A
  ≈ $252,418, Investor B ≈ $226,706 — an earlier draft had A off by
  about $7k from eyeballing it, caught and corrected before commit).
- Used the new `pinVisual: "equation"` mode (added on the credit-utilization
  post) with `equation: "A = P(1 + r/n)^(nt)"` — first post to use it since
  it landed.
- Cross-linked to `index-funds-explained-for-beginners` (compounding is the
  mechanical reason that post's "stay invested" advice works).
- Followed the normal `post/<slug>` branch + PR flow (PR #28) per the note
  left in the prior session — no repeat of the direct-to-main shortcut.
- Learned the hard way: piping `keyword-queue.json` through Python's
  `json.dump` with `indent=2` silently reformatted the *entire* file from
  its original 4-space indentation, producing a 300+ line diff for a
  1-line status change. Caught before pushing (diff review), fixed by
  reverting the file and editing just the one `"status"` field with
  `str_replace` instead. **For next time:** never round-trip this file
  through a JSON library for a single-field edit — use a direct string
  replace so the diff stays proportional to the change.

### Pin investigation (started, then partly overtaken by events)
User reported yesterday's and the day-before's pins hadn't shown up on
Pinterest. Investigation found two different things:
- **credit-utilization-explained** (2 days old at the time): frontmatter,
  feed, and deploy all checked out fine — user confirmed mid-session that
  this one has since pinned. Nothing was actually wrong here; same normal
  RSS latency as the prior credit-post investigation, just a longer wait
  this time.
- **how-to-start-investing-with-little-money** (investing-basics pillar):
  found a real, still-open gap while checking `scripts/generate-pinterest-feed.mjs`
  — `PILLAR_BOARDS['investing-basics']` has been marked "no board created
  on Pinterest yet as of this writing" since it was added. The feed itself
  generates correctly (confirmed both this post and compound-interest-
  explained-simply are in `pinterest-feed-investing-basics.xml`), but with
  no board connected on the Pinterest side, nothing in that feed can ever
  auto-publish regardless of latency. **This is a "create the board and
  connect the feed" action item on the Pinterest UI side, not a code fix**
  — flagged to the user, not yet actioned as of this entry.

### Open items
- **Investing Basics Pinterest board still not created/connected** — new
  this session, blocks pinning for that entire pillar (now 3 posts deep:
  index-funds, how-to-start-investing, compound-interest).
- Pillar pages in GSC still not checked/submitted (carried over).
- Auto-publish scheduling still doesn't exist (carried over).

---

## 2026-08-25 (later) — Published "How to Start Investing With Little Money" + pin, direct to main (no PR)

### What we did
- Wrote and published `how-to-start-investing-with-little-money.md`
  (investing-basics pillar) — next keyword in the queue. Follows the
  depth-treatment template established on credit-utilization-explained:
  worked example, common mistakes, and an explicit "who this is for /
  who should wait" section rather than hedging for everyone.
- Content covers the actual order of operations (employer match → small
  cushion → high-interest debt → investing), why fractional shares +
  $0-minimum accounts make small amounts realistic now, and why a Roth
  IRA is worth prioritizing early given penalty-free contribution
  withdrawals. Cross-links to the index-funds-explained post for the
  "what fund" question this one deliberately doesn't re-explain.
- **Skipped the normal PR flow at the user's request this session** —
  `pin-preview.yml` and `x-draft.yml` only trigger on `pull_request`,
  so both were run locally instead (`node scripts/generate-pin.mjs`,
  `node scripts/generate-x-drafts.mjs --all`) and committed straight to
  `main` alongside the post. `pinApproved: true` and `depthReviewed:
  true` set directly in frontmatter rather than via the usual separate
  review/approval commit.
- Marked the keyword `published` in `content-pipeline/keyword-queue.json`.
- Confirmed `npm run build` succeeds and the post's route generates
  correctly before pushing.

### Note for next session
This was a one-off to skip review latency, not a new default — future
posts should go back through the normal `post/<slug>` branch + PR flow
(gets the pin/X-draft bot commits and a review point before merge)
unless told otherwise again.

---

## 2026-08-25 — Investigated "pin hasn't shown up" for credit-utilization-explained; confirmed everything correct, just Pinterest's normal processing window

Checked why the credit-utilization-explained pin hadn't appeared on the
Building Credit board yet. Traced the whole chain and found nothing
wrong:

- `credit-utilization-explained.md` has `pinApproved: true` and its pin
  PNG exists at `public/pins/credit-utilization-explained.png`.
- `generate-pinterest-feed.mjs` correctly includes it — confirmed by
  fetching the live `pinterest-feed-credit.xml` directly and seeing the
  post's title/link/description/pubDate/enclosure all present.
- The "Deploy to GitHub Pages" workflow run right after PR #27 merged
  (2026-08-24 14:24 UTC) succeeded, so the live feed reflects this.
- The credit feed's RSS auto-publish connection on the Pinterest side
  was already saved/active (confirmed — the Save-button appearance on
  revisiting Settings > Bulk Create Pins > Edit was just from reopening
  the editor, not an unsaved state).

**Conclusion: this was never broken — it's Pinterest's normal RSS
processing latency.** Per Pinterest's own help docs, once a feed is
connected, new items get turned into pins within roughly **24 hours**
of the feed updating (some third-party sources say up to 24-48h).
Deploy landed 14:24 UTC 08-24, so as of this check it was still well
inside that window.

**For next time:** if a pin seems to be "stuck" after a post is
merged and `pinApproved: true`, check in this order before assuming
something's broken: (1) frontmatter has `pinApproved: true` and a pin
PNG exists, (2) the live `pinterest-feed-<pillar>.xml` actually lists
the post, (3) the deploy workflow succeeded after that merge, (4) the
board's feed connection is still active in Pinterest Settings > Bulk
Create Pins. If all four check out, the fix is just to wait — give it
the full ~24h from deploy time before treating it as an actual
problem. Check the board itself (not the settings/feed-editor screen)
to confirm once it lands.

### Open items
- Pillar pages in GSC still not checked/submitted (carried over).
- Auto-publish scheduling still doesn't exist (carried over).

---



Next pending item in `content-pipeline/keyword-queue.json` was "credit
utilization explained" (credit pillar). Written, verified with a local
`npm run build`, opened as **PR #26** (`post/credit-utilization-explained`
branch) and merged. Covers per-card vs. overall utilization and the
statement-closing-date mechanic (the timing quirk that trips people up
more than the concept itself). Queue entry marked `published`; pending
count is now **19** (not 20 as the prior entry's correction note said —
that count was accurate as of 08-23, one item dropped off when this post
published).

**New pin icon**: `scripts/generate-pin.mjs` gained a `gauge`
(speedometer) icon variant, plus a `pinIcon` frontmatter field so a post
can request a specific icon instead of falling back to the pillar
default. Used on this post (`pinIcon: "gauge"`) since utilization-as-a-
lever is a natural fit for a gauge visual, and to keep pin variety going
per the "don't repeat visual types back-to-back" guidance from the prior
credit post.

**Pin approval investigated and resolved**: the pin hadn't reached
Pinterest. Traced the chain — every generated post defaults to
`pinApproved: false` (intentional human-review gate before anything
publishes to Pinterest); `scripts/generate-pinterest-feed.mjs` only
includes posts in `public/pinterest-feed-<pillar>.xml` where
`pinApproved: true`; Pinterest's Bulk Create Pins auto-publish reads
from those feed URLs, so a post at `pinApproved: false` simply never
appears there — not a bug, the same manual gate every prior post has
gone through. Reviewed the generated pin (teal/gold, gauge icon, title
fits, URL footer present) — looked clean, so flipped `pinApproved` to
`true` and committed on this branch (pin image already existed at
`public/pins/credit-utilization-explained.png`).

### Open items
- Pillar pages in GSC still not checked/submitted (carried over,
  still genuinely open).
- Auto-publish scheduling still doesn't exist (carried over from
  08-23 entry — worth a real discussion rather than solving ad hoc).

---

## 2026-08-23 (technically — 03:00-ish, before the calendar day proper) — Daily post: what hurts your credit score

Published a day early / at the very edge of the day, since the user
flagged they'd be unavailable most of tomorrow and likely too tired in
the evening — no auto-publish scheduling exists yet (only
`daily-post-reminder.yml`, which opens a reminder issue at 14:00 UTC,
not an actual publish), so doing it now at the start of the day was the
practical call rather than risk missing it or rushing full publish
automation together at 3am. Next pending item in
`content-pipeline/keyword-queue.json` in order was "what hurts your
credit score" (credit pillar) — written, verified with a full local
`npm run build` (no errors, internal links resolve), opened as **PR #23**
(`post/what-hurts-your-credit-score` branch), `pinApproved` left `false`
pending pin review. Queue entry marked `published`.

Structured around FICO's actual factor weights (payment history 35%,
utilization 30%, length of history 15%, credit mix 10%, new credit 10%)
rather than a generic tips list, plus a dedicated myths section (checking
your own score, income, carrying a balance on purpose, debit card
activity — none of which affect the score) since myth-correction is a
different value proposition than the existing how-to-build-credit post.
Also covered two real 2026-specific developments: rent/utility
reporting (Experian Boost, RentTrack, Esusu) and BNPL plans increasingly
being reported to bureaus — sourced from current 2026 credit-scoring
coverage rather than older general knowledge. Added a reverse cross-link
from `how-to-build-credit-from-scratch.md` to this post. `pinVisual` left
at default (`icon`) since the two posts immediately prior both used
`table`, per the "don't repeat visual types back-to-back" guidance.

### Open items
- PR #23 not yet merged.
- Auto-publish scheduling still doesn't exist — worth a real discussion
  later about whether it's worth building (would mean removing/reducing
  the human review step that currently sits before every post goes
  live), rather than solving it ad hoc at 3am again next time.
- **Correction (added 2026-08-24):** the items below were carried
  over from prior entries but several were already stale even at the
  time this entry was written, due to an unlogged session earlier the
  same day — see the reconstructed entry directly below this one for
  what actually happened and when. PR #19 and #18 were in fact already
  merged (confirmed via `git log` / GitHub: 0 open PRs). The reverse
  cross-link from 50/30/20 → zero-based-budgeting was already added.
  Content-depth treatment had already been extended to more posts than
  "a handful" by this point. Item 3 from the 08-20 feedback was in fact
  acted on (broadened the queue + added 2 pillars) — see the resolution
  note in the reconstructed entry below. The queue also grew well past
  4 items: 20 pending as of 2026-08-24, across all 7 pillars now.
  Genuinely still open: pillar pages in GSC still not checked/
  submitted.

---

## 2026-08-22 (cont. 2), 11:33–12:14 UTC — Reconstructed entry: keyword batch, cross-link, depth treatment batch 2, GoatCounter, two-tier depth tracking

> **Note:** This entry was written after the fact, on 2026-08-24, by
> reconstructing from commit history — it was not logged at the time.
> The actual work is confirmed real and merged directly to `main`
> (no PR trail for these, unlike the PR-based post workflow); the
> narrative below is inferred from commit messages/diffs, not from a
> live session note, so it may be thinner on the "why" than other
> entries.

Six changes landed in this window, after the Pinterest RSS investigation
entry below and before that evening's credit-score post session:

- **Keyword queue**: added 9 keywords to balance pillars (saving,
  app-comparisons, travel-finance, news-trends — travel-finance and
  news-trends are new pillars not in the original 5), then a further 7
  keywords covering irregular-income, cross-border, financial-systems-
  sequence, and tool-led-guide angles, sourced from the Aug 20 feedback.
  Commit message notes site direction was kept broad rather than
  narrowed in response to that feedback.
- **Reverse cross-link**: added from `50-30-20-budget-rule-explained.md`
  to zero-based-budgeting, closing the item that had been sitting open
  in prior entries.
- **Depth treatment batch 2**: extended the worked-example/common-
  mistakes/who-this-is-for treatment to 4 more posts — emergency fund,
  budget for beginners, envelope method, 50/30/20 — on top of the 2
  covered in PR #18.
- **GoatCounter analytics**: added a tracking script to the base layout,
  pointed at `mmd.goatcounter.com`.
- **Two-tier publishing tracking**: added a `depthReviewed` field to the
  content schema plus an `npm run content:depth-status` script, so new
  posts default to `depthReviewed: false` and the depth-treatment
  backlog is visible in tooling instead of tracked ad hoc in this file.
  Backfilled `true` on the 8 posts that already had full treatment at
  that point.

### Item 3 of the 08-20 feedback (content direction) — closing out
Reading the commit evidence together with the 2026-08-24 conversation:
this session's keyword batches were the actual (if unlogged) response
to item 3 from the 08-20 friend feedback below. Rather than narrowing
the site to a few practical angles, the direction taken was to
broaden — all four suggested angles (irregular income, cross-border/
money-across-borders, beginner financial-systems sequence, tool-led
guides) were taken in as new queued keywords, and the cross-border
angle grew into two new pillars (travel-finance, news-trends). Pillar
list is now 7, not 5: budgeting, saving, credit, investing-basics,
app-comparisons, travel-finance, news-trends. Closing item 3 as
decided/acted-on rather than "not yet discussed."

### Open items
- Confirm whether any other unlogged work exists beyond this window —
  this reconstruction was triggered by finding this specific gap, not
  by an exhaustive audit of the whole history.

---

## 2026-08-22 (cont.) — Investigated why Pinterest wasn't showing new pins

### Context
After approving pins for 4 backlogged posts (see entry below) plus the
day's new post, none of the boards showed any movement — every board
stayed frozen at the exact same pin count/age ("3d") from when the
feeds were first connected on 2026-08-18/19, even hours after multiple
merges to `main`. Investigated end-to-end rather than assuming either
"just wait" or "something's broken," since both were plausible.

### Ruled out, in order
1. **Deploy pipeline** — confirmed `deploy.yml` runs on every push to
   `main` and the specific deployments for both approval PRs (#20, #21)
   show `success` via the GitHub deployments API, with a live
   `environment_url`.
2. **Feed file correctness** — regenerated locally and diffed; the
   `pinterest-feed-saving.xml` content, then confirmed live in-browser:
   valid RSS 2.0, correct `<link>`, `<guid>`, `<description>`, `<pubDate>`
   (newest first), and `<enclosure>` pointing at the right PNG for all 3
   saving-pillar posts. No malformed XML, no trailing-slash mismatch
   (the `trailingSlash: 'always'` config from PR #13 only affects
   Astro-routed pages — files under `public/`, including every
   `pinterest-feed-*.xml` and every pin PNG, are served as raw static
   assets with no routing applied, so that fix is unrelated to this).
3. **"Feeds were never actually connected" theory** — this looked
   likely at first (board-level "Edit info and settings" has no RSS
   option at all — confirmed by screenshot, that panel is just cover/
   name/description/privacy/collaborators/personalization/delete).
   Turned out to be a UI location issue, not a missing setup: Pinterest
   puts RSS auto-publish at the **account** level, not per-board, under
   Settings → **Import content → Bulk create Pins → Auto-publish**.
   Checked there and **all 7 pillar feed URLs are already connected
   correctly**, each pointing at the right board. So the pipeline was
   built and connected correctly from the start — this was a real dead
   end to rule out, not wasted effort, since the alternative (a
   never-connected feed) would have meant nothing on Pinterest would
   ever have worked, which didn't match the fact that boards did have
   pins from the initial connection.

### Conclusion: not a bug, just Pinterest's polling
Everything on our side (site, deploy, feed files, Pinterest's own
account-level connection) checks out correct. Pinterest's own docs say
new pins from an RSS feed appear "within 24 hours," but in practice
these feeds haven't picked up anything new in several days despite
multiple content changes in that window. Tried clicking "Edit" on the
Saving Money feed entry (without changing the URL) to see if re-saving
forces an immediate re-check — outcome not yet confirmed as of this
entry.

### Open items
- Confirm whether the "Edit and re-save" nudge actually triggered a
  re-poll on the Saving Money board specifically (test case: 2 new pins
  should appear that weren't there before). If it works, repeat for the
  other 6 feeds.
- If even that doesn't work within another 24 hours, worth contacting
  Pinterest support directly rather than continuing to self-diagnose —
  everything on the site/config side is confirmed correct at this
  point, so any further delay is unambiguously on Pinterest's end.
- Worth revisiting later whether this pipeline should treat "pins show
  up on Pinterest" as unreliable/slow by default (multi-day, not
  same-day) rather than assuming the docs' 24-hour figure, when setting
  future expectations.

---

## 2026-08-22 — Daily post: how to save money on a low income

Published from the queue via Claude chat (manually-provided GitHub PAT,
same pattern as prior sessions). Next pending item in
`content-pipeline/keyword-queue.json` in order was "how to save money on
a low income" (saving pillar) — written, verified with a full local
`npm run build` (no errors, internal links resolve), opened as **PR #19**
(`post/how-to-save-money-on-a-low-income` branch), `pinApproved` left
`false` pending pin review. Queue entry marked `published`.

Structured around one core argument rather than a generic tips list: a
comparison table of expense categories by typical monthly impact vs.
effort to change (housing/transport vs. subscriptions/fees), making the
case that small discretionary cuts get disproportionate attention
relative to their actual dollar impact. Also included a staged worked
example ($2,400/mo take-home, three changes over ~2 months) and a section
on the federal Saver's Credit (2026 income limits: $80,500 MFJ / $60,375
HoH / $40,250 single, sourced from the IRS) — a concrete, often-missed
lever specific to this income range, not generic advice repeated from
other posts. Added a "who this is for / not for" section that explicitly
routes acute-crisis situations (missed rent, shutoff notices) to 211.org
and local assistance programs rather than treating this as a savings-
strategy problem — kept in scope, not just a disclaimer.
`pinVisual: "table"` used (the table renderer added in PR #18) — first
post to use it since that renderer shipped.

### Open items
- PR #19 not yet merged.
- PR #18 (pin variety + content-depth treatment on 2 posts) still not
  merged either — carried over.
- Content-depth treatment still only applied to a handful of posts, not
  the full catalog — carried over.
- 5 topics still pending in the queue (what hurts your credit score,
  credit utilization explained, how to start investing with little
  money, compound interest explained simply, best free investing apps
  compared).
- Item 3 from the 08-20 feedback (content-direction reframing) still not
  discussed — carried over.
- Reverse cross-link from 50/30/20 → zero-based-budgeting still not
  added — carried over.
- Pillar pages in GSC still not checked/submitted — carried over.

---

## 2026-08-21 (cont. 2) — Pin visual variety + content-depth treatment (PR #18)

Second action on the 2026-08-20 external feedback batch — item 1 (depth)
plus a separate pin-variety fix requested in the same conversation
(budgeting-pillar pins all sharing the same pie-chart icon and looking
too similar to each other).

**Pin variety:** added a `pinVisual` schema field (`icon` default /
`equation` / `flow` / `table` / `plain`) and extended
`scripts/generate-pin.mjs` with flow-chain and small-table renderers to
go with the existing equation display. Applied deliberately sparingly,
not to every post: zero-based-budgeting-explained now shows its equation
instead of the pie chart, envelope-budgeting-method shows a 4-step flow
chain, 50-30-20-budget-rule-explained shows a small Needs/Wants/Savings
table, and high-yield-savings-accounts-explained is now a plain
title-forward pin. All other posts unchanged, still on their pillar's
default icon. Also added table/blockquote CSS to BaseLayout.astro so
plain markdown tables and blockquotes render cleanly in post bodies
without needing raw HTML in the `.md` files.

**Content depth:** retrofitted the two posts most directly named in the
08-20 feedback (not a full-site rollout yet):
- `zero-based-budgeting-explained` — added the exact example the
  feedback suggested: full sample budgets at $2,000/mo, $4,000/mo, and
  a variable-income example (as tables), a highlighted equation
  blockquote, a common-mistakes section, and a last-updated note.
- `managing-money-as-a-digital-nomad` — the specific "one-minute read"
  the feedback flagged as too brief. Added the home-bank vs.
  multi-currency vs. local-bank comparison table the feedback asked
  for, a worked currency-conversion cost example, a who-this-is-
  for/not-for section, and primary-source links (CFPB on currency
  conversion fees, IRS Publication 519 on the Substantial Presence
  Test) rather than the previous unsourced version.

Verified with a full local `npm run build` (clean) and regenerated all
11 pins — confirmed the seeded pin generation is still deterministic
for the 7 posts not touched by this change (only the 4 targeted pins
actually changed).

### Open items
- PR #18 not yet merged.
- Depth treatment has only been applied to 2 posts so far — the rest of
  the catalog (8 other published posts) hasn't been touched. Worth
  deciding whether/how far to roll this out, and to which posts.
- Item 3 from the 08-20 feedback (content-direction reframing toward
  irregular-income / cross-border / financial-systems-sequence /
  tool-led-guides angles) still not discussed.
- 6 topics still pending in the queue (unchanged from prior entries).
- Reverse cross-link from 50/30/20 → zero-based-budgeting still not
  added (carried over from 08-19).
- Pillar pages in GSC still not checked/submitted (carried over from
  08-19 SEO session).

---

## 2026-08-21 (cont.) — Editorial policy + corrections policy pages (PR #17)

First concrete action on the 2026-08-20 external feedback batch (item 2,
trust/E-E-A-T signals). Added two new pages, linked from the footer nav:

- `/editorial-policy` — how content is produced/sourced, when a
  "Reviewed by" credit applies (only when someone qualified has actually
  reviewed the piece — not a blanket label, and most posts don't have one
  today), when "last updated" notes apply, and what we don't do
  (paid placement, affiliate-driven rankings).
- `/corrections-policy` — how factual errors get fixed vs. how stale
  rates/figures (expected drift, not "errors") get handled vs. typos.

Deliberately did **not** add a standalone affiliate-disclosure page:
there are no live affiliate links on the site, and the existing
`/about` page explicitly states the site doesn't do affiliate-driven
"best X" rankings. A disclosure page today would be disclosing something
that doesn't exist — flagged this instead of building it, holding off
until an actual affiliate relationship goes live. Contact was already
covered by the existing `/contact` page — no changes needed there.

Also decided (not yet executed): hold off on adding "Reviewed by" tags
to any post until there's an actual qualified reviewer in the loop —
adding the tag now would immediately contradict the policy this PR just
wrote.

### Open items
- PR #17 not yet merged.
- Still to discuss/decide: item 1 (depth) rollout to older posts beyond
  the one it was trialed on (high-yield-savings-accounts-explained), and
  item 3 (content-direction reframing toward irregular-income /
  cross-border / financial-systems-sequence / tool-led-guides angles).
- If/when an affiliate relationship goes live, revisit both the
  About page's current "we don't do affiliate rankings" language and
  add the affiliate-disclosure page at that point.
- 6 topics still pending in the queue (unchanged from prior entry).
- Reverse cross-link from 50/30/20 → zero-based-budgeting still not
  added (carried over from 08-19).
- Pillar pages in GSC still not checked/submitted (carried over from
  08-19 SEO session).

---

## 2026-08-21 — Daily post: high-yield savings accounts explained

Published today's post from the queue. PR #15 (envelope budgeting) merged
since the last entry, with its pin auto-generated. Next pending item in
`content-pipeline/keyword-queue.json` in order was "best high yield
savings accounts explained" (saving pillar) — written, verified with a
full local `npm run build` (no errors), opened as **PR #16**
(`post/high-yield-savings-accounts-explained` branch), `pinApproved` left
`false` pending pin review. Queue entry marked `published`.

Used this post to try out a few items from the 2026-08-20 external
feedback where they fit the topic naturally: a comparison table of what
actually separates one HYSA from another (APY, rate conditions, minimum
balance, fees, access speed, insurance type), a worked numeric example
($10k at checking vs. national-average vs. HYSA rates), a "who this is
for / not for" section, and a common-mistakes section. Deliberately did
**not** name a specific "best" bank or quote a single rate as fact —
researched current rate reporting (NerdWallet, Kiplinger, Experian,
Fortune, Yahoo Finance, US News, CNBC, Bask Bank's own rate page all
current as of mid-August 2026) to ground the *range* described
(Fed target 3.50–3.75%, top HYSAs roughly 4%+ vs. FDIC national average
~0.4%), but treated any single number as a snapshot that will go stale,
consistent with how how-much-emergency-fund.md already handled this same
problem. Linked to FDIC deposit-insurance and Federal Reserve monetary
policy pages as primary sources rather than a bank's marketing page.

### Open items
- PR #16 not yet merged — waiting on review/CI.
- Still haven't decided which other items from the 08-20 feedback batch
  (Reviewed-by, editorial/corrections/affiliate-disclosure pages, the
  3-pillar content-direction reframing) to act on — this session only
  applied the "more depth" piece, and only where it fit one post.
- 6 topics still pending in the queue (how to save money on a low
  income, what hurts your credit score, credit utilization explained,
  how to start investing with little money, compound interest explained
  simply, best free investing apps compared).
- Reverse cross-link from 50/30/20 → zero-based-budgeting still not
  added (carried over from 08-19).
- Pillar pages in GSC still not checked/submitted (carried over from
  08-19 SEO session).

---

## 2026-08-20 (cont.) — External feedback to discuss (not yet acted on)

Feedback below came secondhand (a friend of a friend). Logging verbatim
for a future session — nothing implemented yet.

### 1. Articles need more depth
The fetched digital-nomad guide is listed as a one-minute read. Useful,
but too brief to compete consistently on high-value financial searches
where established publishers provide examples, tables, sources,
country-specific caveats, and decision support. For each important
guide, aim for:
- A clear answer in the first 2–3 sentences
- A realistic worked example with numbers
- A "who this is for / not for" section
- Specific trade-offs and common mistakes
- Links to primary sources where a claim depends on laws, rates, tax
  rules, fees, or product terms
- A practical next step or downloadable/template-like tool

Example given: in the zero-based budgeting guide, include a full sample
monthly budget at $2,000, $4,000, and variable-income levels — not only
a definition. For the digital-nomad article, add a comparison table for
home bank vs. multi-currency account vs. local bank, with clearly dated
fee/product details and source links.

### 2. Trust/E-E-A-T signals
- Add "Reviewed by" only when a qualified reviewer has actually
  reviewed it.
- Add "Last updated" dates and explain what was updated when changes
  are material.
- Cite official sources — government consumer agencies, central banks,
  regulators, tax authorities, fund prospectuses, and app pricing/terms
  pages.
- Add an editorial policy, corrections policy, affiliate disclosure,
  and contact method.
- Avoid generic AI-style volume. Google's stated direction: AI use
  itself is not the deciding factor; original, helpful, high-quality
  content with demonstrable E-E-A-T is.

### 3. Content direction
Rather than trying to cover every finance subject, make the site known
for a few unusually practical angles:
- Budgeting for irregular income: freelancers, creators, commission
  earners, and gig workers.
- Money across borders: remote workers, digital nomads, multi-currency
  budgeting, transfer fees, and tax-residency checklists.
- Beginner financial systems: a sequence from first budget → emergency
  fund → debt/credit → investing basics.
- Tool-led guides: calculators, checklists, budget templates,
  bank/app comparison frameworks.

### Open items
- Discuss and decide which of the above to act on — none implemented
  yet. Worth weighing against the existing "reviewed by" / editorial
  policy pages already noted as open in earlier entries.

---

## 2026-08-20 — Daily post: envelope budgeting method

Published today's post from the queue (session done via Claude chat with a
manually-provided GitHub PAT, same as the 08-19 SEO session). Next pending
item in `content-pipeline/keyword-queue.json` in order was "envelope
budgeting method" (budgeting pillar) — written, verified with a full local
`npm run build` (no errors, internal links resolve), opened as **PR #15**
(`post/envelope-budgeting-method` branch), `pinApproved` left `false`
pending pin review, matching the existing convention. Queue entry marked
`published`.

Deliberately used a cash-vs-digital comparison structure with an explicit
recommendation (digital as the practical default, cash for one specific
overspending pattern) rather than the numbered-steps format used by the
last two budgeting posts — per the standing "vary structure, keep a point
of view" editorial guidance. Cross-links to zero-based-budgeting-explained,
50-30-20-budget-rule-explained, and how-to-make-a-budget-for-beginners.

### Open items
- PR #15 not yet merged — waiting on review/CI.
- 5 topics still pending in the queue (best high yield savings accounts,
  how to save money on a low income, what hurts your credit score, credit
  utilization explained, how to start investing with little money, best
  free investing apps compared).
- Reverse cross-link from 50/30/20 → zero-based-budgeting still not added
  (carried over from 08-19).
- Pillar pages in GSC still not checked/submitted (carried over from
  08-19 SEO session).

---

## 2026-08-19 (latest, cont. 11) — SEO/indexing session with Claude (chat) + backlink strategy research

### Context
This entry covers a full session done via Claude chat (not Claude Code in-repo)
using a manually-provided GitHub PAT for repo read/write access. Starting point:
a note saying moneymattersdaily.money wasn't showing in Google search results
(moneymatterdaily.com, a similarly-named unrelated/low-quality site, was
showing instead).

### Search Console findings — mostly already resolved, small real bug found
Checked GSC directly (screenshots from the user, who has an existing verified
domain property already set up — not done in this session):
- Sitemap: submitted 2026-08-18, status Success, 13 pages discovered. Already
  fine, no action needed.
- Homepage: confirmed "URL is on Google" / indexed.
- Individual post URLs: mixed — some already indexed on their own
  (`managing-money-as-a-digital-nomad` for example), others showed "URL is not
  on Google" and were manually submitted via Request Indexing
  (`how-to-make-a-budget-for-beginners`, plus the user worked through most of
  the rest of the post list, about/contact/disclaimer pages, until hitting the
  ~10-12/day manual submission quota — pillar pages not yet checked, carry
  over to next session).

### Real bug found and fixed: canonical/sitemap trailing-slash mismatch (PR #13, merged)
Inspecting `how-to-make-a-budget-for-beginners` (no trailing slash) in GSC
showed "No referring sitemaps detected" even though the sitemap was confirmed
successful. Root cause: `scripts/generate-sitemap.mjs` always emits URLs with
a trailing slash (walks `dist/` for `index.html`, matching the directory-style
static build output), but `BaseLayout.astro`'s canonical/OG tags were built
from `Astro.url.pathname` — whatever format a page happened to be requested
with — so canonical tags didn't consistently match the sitemap's URLs.

Fix, PR #13 (`fix-trailing-slash-canonical` branch, now merged to `main` and
deployed):
1. `astro.config.mjs` — added `trailingSlash: 'always'`, forcing canonical/
   OG/Twitter URLs to always include the trailing slash, matching the
   sitemap.
2. Follow-up caught while verifying #1 with a real `npm run build`: every
   hardcoded internal `<a href>` (nav + footer in `BaseLayout.astro`, the
   about/contact/disclaimer pages, the pillar/post loop templates in
   `[pillar].astro`/`[slug].astro`/`index.astro`) and two manual cross-links
   inside blog post markdown itself (`how-much-emergency-fund.md`,
   `zero-based-budgeting-explained.md`) were still missing trailing slashes.
   Left alone, every link on the site would've pointed at a URL that didn't
   match its own destination page's canonical tag — same inconsistency,
   just moved from "sitemap vs. canonical" to "internal links vs.
   canonical." Fixed all of them.
3. Verified: full local build (20 pages, no errors) + a script checking
   every `href="/..."` in the built HTML against actual built page paths —
   zero broken/mismatched links before pushing.

Net effect going forward: Google's regular crawler should now discover new/
updated pages via consistent sitemap↔canonical↔internal-link signals,
without needing manual Request Indexing on every single new post.

### Confirmed: no comment system exists — intentional, not an oversight
Checked the full source tree for any comment functionality (none found).
This matches the README's stated "plain and credible," no-lead-gen,
no-engagement-funnel design intent for a YMYL finance site — not a missing
feature. If ever revisited, a static-site-compatible option like Giscus
(GitHub-Discussions-backed, no server) would be the cheapest fit — not
pursued this session.

### Backlink strategy — researched, mostly steered away from riskier tactics
Explored what's realistic for link-building at this stage:
- **Rejected as unreliable/risky**: bulk "300+ guest post site" listicles
  (identified as classic link-farm directories — templated boilerplate
  copy repeated verbatim across unrelated domains is the tell; Google's
  Sept 2025 update specifically targeted these networks in YMYL niches).
  Also checked Wise Bread specifically as a named example — its real
  "guest post" page turned out to be invite-only/writer-recruitment
  (unpublished samples required, sent to a hiring email), not an open
  backlink exchange.
- **Rejected as unrealistic for a new site**: "best personal finance
  blogs" roundup lists — these are editorially curated by each site's own
  staff about already-established blogs (Wise Bread, Mr. Money Mustache,
  Financial Samurai, etc.), not open-submission lists a new/unknown site
  could get added to.
- **Identified as the realistic path**: journalist source-request
  platforms (post-HARO landscape) — Source of Sources (free, HARO's
  original founder's replacement), Qwoted (free tier), Featured (revived
  HARO brand, free daily digest), #JournoRequest on X/Bluesky. You answer
  a real journalist's question with a specific, quotable, ready-to-use
  answer; if used, you get a byline + real editorial backlink regardless
  of how new/small your site is. Lower effort per attempt than guest
  posting, no bad-neighborhood risk, doesn't require existing authority.
  **Not yet signed up for or used** — next step if pursued.
- **Resource-page outreach**: two email templates drafted (a "add my
  guide to your resource list" pitch and a guest-post pitch) — kept as
  optional/secondary, lower expected hit rate than the journalist-query
  route. Not sent to anyone yet; no real target list built (would need
  real resource/roundup pages to still be found, not done this session).

### Open items
- Pillar pages (`/budgeting`, `/saving`, `/credit`, `/investing-basics`,
  `/app-comparisons`) not yet checked/submitted in GSC — quota was hit
  before reaching these. Resume next session (quota resets daily).
- Backlink outreach: no actual sending done this session — research and
  strategy only. Journalist-platform signup/usage not started.
- Envelope budgeting (next item in `content-pipeline/keyword-queue.json`)
  and the other 5 pending queue topics still not written.

---

## 2026-08-19 (latest, cont. 10) — Top-of-file banner + daily post reminder automation

### Banner added
Added a "read this first" banner at the very top of this file after
today's read-order mistake (see "cont. 9" below) — points anyone
opening this file straight at the current section and warns that the
bottom is the oldest entry, not the latest.

### Daily post reminder — chose reminder-only, not full auto-generation
Two options considered for "at least one post a day":
1. **Reminder only** (built): `.github/workflows/daily-post-reminder.yml`
   runs daily at 14:00 UTC, checks git history for a post added to
   `src/content/blog/` that day; if none, opens a GitHub issue
   (`content-reminder` label) naming the next `"pending"` keyword from
   `content-pipeline/keyword-queue.json`. Companion workflow
   `close-post-reminder.yml` auto-closes that issue once a post
   actually lands on `main`. No content is generated or committed by
   either workflow — reminder/tracking only.
2. **Full auto-generation** (not built): an LLM writes the whole post
   and opens a PR unattended. Skipped on purpose — this project
   already has a logged entry about the site "feeling AI-generated"
   where the fix was editorial (specificity, varied structure, an
   actual point of view), not a tooling fix, and X posting was kept
   manual for the same review-quality reason. Revisit only if there's
   a real editorial-review step in front of anything auto-generated.



Confirmed via GitHub Pages settings screenshot: DNS check successful,
custom domain `moneymattersdaily.money` set, **Enforce HTTPS checked
and active**, site live at https://moneymattersdaily.money/. No action
needed here — this was already effectively done, just not visually
confirmed until now.

Also correcting a mistake from earlier today: a status check of this
file read from the bottom (oldest entries, 2026-08-17) instead of the
top (newest), so posts/images/social-links/hello@ were reported as
still-open when they'd already been resolved days ago in later
entries. No duplicate NOTES files exist — just the one, newest-first.
The stale historical "Open items" block near the bottom of the file
was reverted to its original wording as an accurate record of what
was open *at that point in time*; only entries dated 2026-08-19 or
later reflect current status.

## 2026-08-19 (latest, cont. 8) — Pin equation field + X algorithm research (link/image placement)

### Pinterest pin: optional equation field
Added a reusable `equation` frontmatter field (`src/content.config.ts`) so
any post can show a short formula on its pin, rendered in a bordered box
in the gap between the pillar icon and title (`generate-pin.mjs`). Used
it on the zero-based-budgeting post: "Income − Expenses = $0". Confirmed
optional/non-breaking by regenerating a post without the field
(how-much-emergency-fund) and diffing the output — identical to before.
Pushed onto the still-open PR #11 branch, not merged yet.

### X posting format changed: link moved out of the main post
Researched current X algorithm behavior before answering a question about
whether the drafted posts needed images. Two findings, both acted on:

1. **Images**: worth attaching — posts with native images get roughly a
   15–25% reach lift over text-only. The existing Pinterest pin PNGs
   double as this; no new asset needed.
2. **Links**: since ~Q1 2026, X's algorithm suppresses reach by
   30–50%+ (multiple independent sources; some report "near-zero"
   engagement) for non-Premium accounts when a link sits in the main
   post body — X wants to keep users on-platform. The account isn't on
   Premium, so this applies in full. Workaround used industry-wide:
   post the text alone (with image attached), then reply to your own
   post with just the link, in a separate reply.
Separately confirmed: the site domain printed as text on the pin images
themselves is **not** treated as a link by the algorithm — no evidence
X OCR-scans images for URLs — so that's unaffected and actually helps
attribution survive reposts/screenshots even without a clickable link.

`scripts/generate-x-drafts.mjs` rewritten to output this format
directly: a link-free main post + a separate "first reply" block with
just the URL, for every draft. Regenerated all 9 existing drafts via
`--all` in the new format. Pushed to the PR #11 branch.

### Open items
- **Correction**: PR #11 was already merged (`adde76e`) — not still
  open as logged below. What's actually pending is a *new*, separate
  commit pushed to the same branch name
  (`post/zero-based-budgeting-explained`) after that merge — the X
  draft format rewrite (link-in-reply, main post + pin image). That
  needs its own PR opened and merged, it's not a continuation of #11.
- X drafts still require manually attaching the pin image and manually
  posting the reply — no automation, by design (see earlier entries on
  why X API automation is on hold).

## 2026-08-19 (latest, cont. 7) — Started publishing from the content queue: one post per day

Found the existing article backlog at `content-pipeline/keyword-queue.json`
(10 pending topics across 5 pillars, 5 already published). Deliberately
publishing one at a time rather than batching — the "Daily" in the site
name is meant literally, so a daily publish cadence matches the brand
better than dumping several posts at once.

**First post published from the queue:** "Zero-Based Budgeting Explained"
(budgeting pillar) — chosen as the next item in queue order, and because
it pairs naturally with the already-live 50/30/20 post (cross-linked both
directions... actually only linked from the new post to the existing one,
worth adding the reverse link on the 50/30/20 post in a future pass).
Opened as **PR #11** rather than pushed straight to `main`, matching the
existing review pattern (`pin-preview.yml` / `x-draft.yml` workflows run
on blog-post PRs; `pinApproved` left `false` pending human review of the
generated pin, same convention as all other existing posts). Verified
locally with a full `npm run build` before pushing — page compiles,
internal links resolve, Pinterest pin renders correctly with the new key
mark from the previous entry.
`content-pipeline/keyword-queue.json` updated to mark this keyword
published.

### Open items
- PR #11 not yet merged — waiting on review/CI.
- 9 topics still pending in the queue. Cadence going forward: one per
  day, picking the next in queue order unless told otherwise.
- Still open: add a reverse cross-link from the 50/30/20 post to this
  new zero-based-budgeting post.

## 2026-08-19 (latest, cont. 6) — Key mark added to Pinterest pins + built X header banner

### Clarified profile-picture file choice
Both Pinterest and X flatten transparent PNGs onto their own default
backing rather than adapting live like `favicon.svg`'s dark-mode CSS
swap does (that only works because it's a live SVG; a static PNG
can't respond to page theme). So: use
`docs/logo/profile-pic-teal-bg-400.png` (solid teal circle) for both
platforms' profile picture upload, not the transparent version. The
transparent PNG is still useful for watermarking/overlay use, just
not as the direct profile picture.

### Pinterest pin template (`scripts/generate-pin.mjs`) — added the mark
Checked the actual pin-generation code before assuming anything was
"decorative and unrelated" — correction to how this was described
earlier in conversation: the big circular graphic on each pin (pie
chart on budgeting pins, piggy bank on saving, etc.) is each pillar's
own dedicated large-format icon, a deliberate separate icon set for
pin art, not a stray unrelated graphic. Left that as-is.
What was actually missing: the wordmark ("MONEY MATTERS DAILY") had
no brand mark next to it anywhere in the template. Added a
`keyMark()` helper — same key shape/proportions as the header and
favicon — placed above the wordmark, offwhite stroke (dark teal won't
show against the pin's dark teal background, unlike the favicon which
can rely on a CSS dark-mode swap that doesn't exist on a rendered
PNG). Regenerated all 8 existing pins via `node scripts/generate-pin.mjs
--all` so they carry it now; verified against both a 4-line title and a
longer pillar label (Travel & Nomad Finances) for overlap before
committing. Future posts get the mark automatically since it's in the
template, not hand-added per image.

### Built the X header banner
`docs/logo/x-banner-1500x500.png` — key mark, wordmark, and a small
pillar tagline, teal gradient background matching the pin template's
palette. Checked the layout stays clear of the bottom-left zone where
X's UI overlaps the circular profile picture on top of the banner.
No equivalent was needed for Pinterest — it has no profile banner,
only per-board cover thumbnails (which pull from pin images, not a
logo placement).

### Open items
- Files ready but not yet uploaded anywhere: profile pictures (both
  variants), the X banner. All manual upload steps.
- Only `favicon.svg` has the dark-mode CSS swap; every other
  placement (pins, banner) is a static export with a color choice
  baked in at generation time — correct as long as each background is
  fixed (dark teal in both current cases), but worth remembering if a
  future placement needs a light background.

## 2026-08-19 (latest, cont. 5) — Logo decision finalized: key mark, wired in for real

### Abandoned the leaf entirely
After the outline-redraw draft (previous entry), explored non-leaf
directions instead of continuing to patch the leaf's generic-template
problem. Rejected in order: growth/circle, bar-chart, and sparkline
concepts (too close to a trading/investing-app look, which isn't the
site's intent); "M" monogram (two rounds of attempts didn't resolve
into a readable letterform); simplified single-leaf silhouettes
(flagged as reading unintentionally suggestive once reduced to a plain
curved almond shape — this is why the leaf direction was dropped
altogether, not just the fill style); book/bookmark and overlapping-
circles concepts (all rejected, no specific reason given). **Landed
on a key mark** — round bow, single shaft, two teeth, small center
hole — stroke-only, same construction as `PillarIcon.astro`
(hollow, `currentColor`-style teal stroke). Chosen for reading clearly
as a distinct object with no ambiguity, and being uncommon in
finance-blog branding specifically (vs. leaf/shield/chart, which are
saturated).
Iterated shaft orientation (diagonal "skeleton key" vs. upright) —
picked upright for its tighter, more square bounding box, which
crops better into a circle (profile pictures) and favicons.
Checked legibility at true 16px/32px favicon size: 32px is fully
crisp; 16px is recognizable but the two teeth notches soften toward
one shape at that size. Decided this was an acceptable tradeoff — a
single-size file is used everywhere rather than maintaining a separate
simplified favicon-only variant, matching the "keep it simple unless
proven necessary" call made here rather than the earlier
detailed/simplified split done for the leaf mark.

### Shipped — replaces the leaf work, live on the actual site now
Unlike the leaf mark (which only ever lived as unused files in
`docs/logo/`), the key mark is now wired into the real site:
- **`public/favicon.svg`** — replaced the old, unrelated mountain/
  torch shape with the key mark. Kept the existing
  `prefers-color-scheme: dark` swap pattern (teal → white in dark
  mode).
- **`public/favicon.ico`** — regenerated as a real multi-resolution
  icon (16/32/48px embedded) from the new mark. Replaces the old
  orphaned file, which was a single 32px PNG mislabeled `.ico`, in an
  unrelated black/magenta color scheme, and wasn't referenced by any
  code (browsers may still auto-request it by convention, so it
  wasn't fully inert despite being dead code).
- **JSON-LD `Organization.logo`** (`BaseLayout.astro` line 37) —
  updates automatically, no code change needed; it already pointed at
  `/favicon.svg` by path.
- **Site header** (`BaseLayout.astro`) — was text-only
  (`{siteName}`, no image). Added the mark at 30px next to the
  wordmark; tested 24px first, felt like a stray bullet next to the
  bold wordmark rather than a mark, sized up. Verified via an actual
  `npm run build` + screenshot of the built output, not just an
  isolated mockup.
- **`docs/logo/mark-key.svg`** — standalone source file, inline
  color attributes (not the `<style>`-tag approach used in
  `favicon.svg`, since third-party upload targets like Pinterest/X
  may strip `<style>` tags).
- **`docs/logo/profile-pic-transparent-400.png`** and
  **`profile-pic-teal-bg-400.png`** — ready-to-upload 400×400
  Pinterest/X profile picture exports; transparent-background and
  solid-teal-circle-background variants, confirmed alpha channel
  present on the transparent one.

### Open items
- Profile pictures not yet actually uploaded to Pinterest/X — files
  are ready in `docs/logo/`, upload is a manual step.
- All the recolored/simplified **leaf** mark files from the previous
  two entries (`full-lockup-teal.png`, `mark-detailed-teal.png`,
  `mark-simplified.svg`, etc.) are now superseded and unused — left in
  place in `docs/logo/` for reference/history, not deleted.
- 16px favicon softness (teeth notches blurring) accepted as a known,
  minor tradeoff — not revisited unless it becomes a real complaint.

## 2026-08-19 (latest, cont. 4) — Logo: outline redraw attempt, plus found 3 disconnected identities on the live site

### Redraw direction changed: leaf shape kept, fill style dropped
Followed up on the pillar-icon style-mismatch flag from the previous
entry. First explored moving off the leaf shape entirely (growth/circle,
bar-chart, sparkline, "M" monogram concepts) to solve the AI-template
concern at the same time — rejected: chart/trendline shapes read as
"trading app" (not the site's intent), the monogram sketches didn't
resolve into a clear "M," and simplified single-leaf silhouettes were
flagged as reading unintentionally suggestive once simplified down to
a plain curved almond shape. Decision: keep the leaf concept (the
three-leaflet sprig from the existing detailed mark), but redraw it as
a stroke-only outline to match `PillarIcon.astro`'s construction
(hollow, `currentColor` stroke, ~1.6 weight equivalent), rather than
solid fill. Traded off knowingly: this fixes the stroke-vs-fill
mismatch but does **not** resolve the generic-leaf-logo-template
concern — accepted as a deliberate tradeoff, not a fix.
Status: draft outline traced by hand (no vector source file exists for
the original detailed mark, only the PNGs in `docs/logo/` — traced
from those, not pixel-exact). Not yet finalized or saved to the repo.

### Found: the live site currently has 3 disconnected logo identities
Checked what's actually wired into `src/layouts/BaseLayout.astro`
before going further, since none of the `docs/logo/` work (recolor,
simplified mark, this outline draft) was connected to anything live:

1. **`public/favicon.svg`** — the real browser tab icon (line 73) and
   the JSON-LD `Organization.logo` field crawlers read (line 37). An
   abstract mountain/torch shape, black line art on transparent
   (white in dark mode via `prefers-color-scheme`). Unrelated to the
   leaf mark.
2. **`public/favicon.ico`** — same mountain/torch silhouette as the
   SVG, but a completely different export: single 32×32 PNG
   relabeled `.ico` (not a real multi-res icon file), white shape on
   a black rounded-square background with a magenta/pink accent —
   a color not used anywhere else in the site's teal palette. **Not
   referenced anywhere in `BaseLayout.astro`** — dead/orphaned file,
   though browsers may still auto-request `/favicon.ico` by
   convention despite the explicit `<link rel="icon">` override.
3. **Site header** — plain text (`{siteName}`), no logo image at all
   (line 81).
Also clarified: `og:image`/`twitter:image` (lines 66/71) is an
unrelated, separate pipeline — a per-page optional prop for share
preview images (e.g. a post's Pinterest pin), not a logo slot. Most
pages currently pass nothing and show no social preview image. Don't
conflate fixing the logo with fixing this.

Net effect: the leaf mark (any version, including all the recolor/
simplify work) exists only as files in `docs/logo/` — it isn't the
favicon, isn't the JSON-LD logo, isn't in the header. Stranded until
deliberately wired in.

### Open items
- Outline leaf redraw: still a hand-traced draft, not finalized or
  committed.
- Once a final mark is chosen: needs to replace `favicon.svg`'s
  shape, update the JSON-LD `logo` URL, and a decision made on
  whether to add it to the header (currently text-only).
- `favicon.ico` orphan: delete, or regenerate a proper multi-res
  version matching the final mark — undecided.
- Generic-leaf-template concern from the previous entry remains
  open and accepted as a known tradeoff, not resolved.

## 2026-08-19 (latest, cont. 3) — Logo review: recolored to teal, simplified mark for small sizes

### Honest review of the drafted logo (leaf mark + serif wordmark)
What worked: serif caps wordmark reads editorial/trustworthy rather than
startup-generic, good instinct for finance; leaf mark is competently
drawn with good negative-space vein lines; two-line stack works as a
square avatar.

Flagged before shipping it everywhere:
- **Color mismatch** — original leaf green didn't match the site's
  actual accent teal (`#1c4a4a`)/mid-teal (`#5b8a8a`) at all; would
  clash between site chrome and logo if placed side by side.
- **Style clash with the existing pillar icon system** — the site's
  pillar icons (`PillarIcon.astro`) are deliberately thin-stroke,
  hand-drawn line icons; this logo is solid-fill/organic-curve, a
  different visual language. Still true after this pass — not fixed,
  a decision still pending (see open items).
- **Leaf-icon + serif-caps wordmark is a very common AI-logo-generator
  template** (Looka/Canva/ChatGPT-style output for "wellness/finance"
  briefs) — risks undercutting the "not AI-generated" effort already
  put into the hand-drawn pillar icons. Still an open call, not
  resolved by recoloring alone.
- **Fine detail (vein lines, thin stem) wouldn't survive small sizes**
  — addressed this pass, see below.

### Recolor: math-based pixel remap, not a filter
Original had 2 flat foreground colors on white
(`rgb(5,77,59)` dark text/outline, `rgb(143,189,79)` light leaf fill).
For each pixel, solved the actual alpha-blend ratio against those two
source colors (not an approximate hue shift), then re-composited using
the site's real palette — `#1c4a4a` for the dark/text color,
`#5b8a8a` for the light leaf color — onto a transparent background.
Preserves original anti-aliased edges with no fringing.

Files (`docs/logo/`):
- `full-lockup-teal.png` — full wordmark + tagline, recolored,
  transparent bg. For header/OG-image/large use.
- `mark-detailed-teal.png` — original fine-detail leaf only,
  recolored, transparent bg. Large-size use only (see below for why).
- Originals kept alongside (`full-lockup-original.png`,
  `mark-detailed-original.png`) for reference.

### Simplified mark for small sizes (profile picture use, not the browser favicon)
Confirmed the site's actual browser favicon (`public/favicon.svg`) is
a separate abstract "M" monogram, unrelated to this leaf logo — so
"small sizes" here means Pinterest/X profile-picture thumbnail scale,
not the favicon.

Hand-built `docs/logo/mark-simplified.svg` as an actual vector (not a
raster trace): dropped the tiny third leaflet from the original (it
vanishes below ~80px anyway), thickened the vein gaps, simplified
curves, and centered the composition so a circular crop (how
Pinterest/X actually display profile photos) doesn't clip the stem
the way the original's off-center trailing stem would have.
Rendered and checked at 400/128/64/32px plus a circular-crop mockup —
holds up clearly even at 32px. `mark-simplified-400.png` is the
ready-to-upload profile picture file.

### Open items
- **Not yet decided**: whether to (a) keep this logo as-is now that
  it's teal and has a small-size-safe mark, or (b) address the pillar-icon
  style mismatch / AI-template-pattern concerns with a redesign.
  Recoloring and simplifying didn't resolve either of those two flags
  — they're still open calls, not fixed.
- Logo files are committed to the repo (`docs/logo/`) but not yet wired
  into the actual site (header currently just shows text
  `MoneyMattersDaily`, no image) or uploaded as the live profile
  picture on Pinterest/X — still manual steps once the style question
  above is settled.

## 2026-08-19 (latest, cont. 2) — X posting: manual for now, drafting automated

### Decision: hold off on X posting automation
X killed its free API tier in Feb 2026 — now pay-per-use, prepaid with
a card. Roughly $0.015/post with no link, ~$0.20/post with a link
(posts driving traffic to the blog will have one). Not expensive at
current volume (~$1.60-4/month for 8-20 posts), but it's a new
recurring cost requiring card-on-file, unlike Pinterest's free posting
API. **Decided to post manually for now** and revisit X automation
once Pinterest's own posting automation (still just planned, not
built — see the 2026-08-17 entry) is actually running and there's a
proven cadence to match.

### Built instead: free draft-text generator (no API, no posting)
`scripts/generate-x-drafts.mjs` (`npm run x:drafts`) generates
copy-paste-ready X post text per blog post — title + description,
trimmed to fit X's 280-char limit with room reserved for the link.
Writes to `content-pipeline/x-drafts.md`. Idempotent: only adds drafts
for posts that don't have one yet; re-running never overwrites an
existing draft unless that post's slug is passed explicitly, so
hand-edited text survives. Same PR-trigger pattern as the pin-preview
workflow: `.github/workflows/x-draft.yml` runs on blog-post PRs and
commits the new draft(s) back onto the branch — text only, no API
calls, nothing auto-posted anywhere.

Also fixed an accidental duplicate `devDependencies` key in
`package.json` noticed while in there (harmless, but cleaned up).

## 2026-08-19 (latest, cont.) — X account created: @MoneyMattersDly

### Resolved: X signup, fully unblocked
The moderation fix worked — approving `info@x.com`'s pending message
got the verification code through immediately. Account created:
- Display name: `MoneyMattersDaily` (matches site branding capitalization)
- Handle: `@MoneyMattersDly` (X's 15-char limit forced a shortened
  handle — this happens to exactly match the placeholder
  `twitter.com/moneymattersdly` already sitting in the site footer, so
  **no code change needed there**; X handles are case-insensitive in
  URLs)
- Interests selected: Business & Finance, News, Technology (matches
  site content pillars — avoided Politics/Crypto/Memes/Gaming etc. to
  keep early algorithmic suggestions on-brand)
- Followed 1 required starter pack: Hedge Funds (closest fit to actual
  content vs. the CEO/startup/diplomat pack options)

### Profile setup (in progress)
Decided to mirror the Pinterest setup approach — reuse existing site
assets/voice rather than new stock content:
- Profile photo: site favicon (`public/favicon.svg`/`.ico`)
- Bio: matches homepage tagline tone (plain-language, no-jargon
  positioning)
- Website field set to `https://moneymattersdaily.money`
- Declined the "Get Verified" (paid Premium) prompt — same call as the
  ad-network timing decision, not worth it pre-traffic
- Left location blank (public-facing field here, unlike Pinterest's
  backend-only country setting — no reason to disclose Ethiopia
  publicly on the account)

## 2026-08-19 (latest) — Root cause found: X signup "silent block" was moderation, not X

### Resolves the open "X signup retried, same silent block" item
Checked `contact@`'s Conversations → Pending queue in Google Groups
(`groups.google.com/a/moneymattersdaily.money/g/contact/pending-messages`)
and found 3 held messages — all `info@x.com` verification-code emails
from earlier X signup attempts (3 separate codes, ~15min apart), never
approved into the inbox.

**Root cause**: the group is holding messages from first-time/unknown
external senders for moderation, even though the general "Who can post
→ External" access setting is Allowed. X's verification emails were
never actually blocked or lost — they were arriving and sitting
unseen in this queue the whole time. That's what looked like a
"silent block" on the X side across multiple retries; it was actually
this group waiting on manual approval that nobody was checking.

**Status**: the 3 held codes are stale (verification codes expire in
minutes, these are hours old) — not usable. Next step before retrying
X signup again: find and disable the moderation hold on first-time
external senders in Group settings, *then* retry so the next
verification email lands directly in the inbox instead of the pending
queue.

### Also verified as part of this pass
- Subscription/delivery setting for the sole member (Mikias A Nedha,
  `mike@teredatrades.com`) is **"Each email"** — no digest delay, this
  part was already correct.
- Access settings for the group (`contact@moneymattersdaily.money`):
  external senders are allowed to post; "Allow external members" = No
  only affects who can join as a member, unrelated to who can send.

## 2026-08-19 (later) — Contact address decision + group setup verification

### `hello@` → `contact@` decision (missed from the original email setup log)
Originally planned as `hello@moneymattersdaily.money` (see the 2026-08-17
Google Workspace email section below) — decided against that and went
with **`contact@moneymattersdaily.money`** instead, judged more
professional/standard for a finance site's public contact address.
Should have been logged at the time; recording it now since it wasn't.

### Contact group verified end-to-end
`contact@moneymattersdaily.money` is a Google Group (not a full mailbox),
custom access type. Confirmed in Admin Console:
- Sole member: Mikias A Nedha (`mike@teredatrades.com`), role Owner.
- Access settings: **External senders can post** (checkmark on
  "Who can post" → External) — mail from outside senders (contact-form
  visitors, customers) will actually reach the group, not bounce.
- "Allow external members" = No — this only controls who can *join* the
  group as a member, unrelated to who can *send* to it; doesn't affect
  the above.

### Open items
- Still to verify: the member's email delivery preference (digest vs.
  every email) and setting up "Send mail as" so replies go out from
  `contact@moneymattersdaily.money` instead of the personal address.

## 2026-08-19 — SEO/AI-crawlability review + fix (PR #10)

### Review, before adding any new articles
Checked robots.txt, sitemap, page markup, and structured data against
production (`https://moneymattersdaily.money`) to confirm what's actually
crawlable before writing more content on top of it.

- **robots.txt**: `User-agent: * / Allow: /`, sitemap declared — live
  matches repo exactly. No disallow rules, so AI crawlers (GPTBot,
  ClaudeBot, CCBot, PerplexityBot, etc.) are allowed same as search
  engines. No change needed.
- **Sitemap**: auto-generated post-build by walking real `dist/` output
  (`scripts/generate-sitemap.mjs`), so it can't drift from actual pages.
  No change needed.
- **Meta tags**: title, description, basic OG tags were present, but
  nothing else — no canonical tag, no `og:image`, no Twitter card meta,
  no structured data anywhere in the codebase.
- **No Search Console (or equivalent) connector available** in this
  environment — could verify crawlability/markup, not live
  indexing/impressions data.

### Fixed (PR #10, `seo-canonical-jsonld` branch)
- `BaseLayout.astro`: added `<link rel="canonical">` (derived from
  `Astro.site` + `Astro.url.pathname`, so it's automatically correct on
  every route), `og:url`, `og:site_name`, `og:image`/Twitter card meta
  (optional — falls back to a `summary` card when no image is passed),
  and site-wide `Organization` + `WebSite` JSON-LD rendered on every page.
- `blog/[slug].astro`: passes `og:type=article`, reuses each post's
  existing Pinterest pin (`/pins/<slug>.png`) as the OG/Twitter preview
  image (no new asset needed), and adds an `Article` JSON-LD block
  (headline, dates, author, publisher, `mainEntityOfPage`).
- Verified with a local `npm run build` — canonical tag, OG/Twitter meta,
  and both JSON-LD blocks confirmed in the built HTML on a post page and
  the homepage (homepage correctly has no Article block/og:image).
- Non-blog pages (about/contact/disclaimer/pillar pages/home) get the
  canonical tag and site-wide JSON-LD automatically with no per-page
  changes, since those props are optional on `BaseLayout`.

## 2026-08-18 (latest) — Pin icons/variation, budgeting post, all pillar feeds live

### Pin template: per-pillar icons + per-post variation
- All pins were rendering from the exact same template — only accent
  color and title text changed — so posts sharing a pillar looked
  like near-duplicates. Reworked `scripts/generate-pin.mjs`:
  - One original, hand-drawn line icon per pillar (pie chart /
    piggy bank / credit card / bar chart+arrow / phone checklist /
    globe+plane / megaphone) — not sourced from any icon set.
  - A seeded pseudo-random layer per post (icon rotation, horizontal
    drift, scale, scatter-dot placement) derived from the post slug.
    Same post always renders identically on re-run (stable git
    diffs); different posts in the same pillar now look distinct.
  - Regenerated all pins with `--all`, reviewed each pillar's icon
    visually before merging. PR #8.

### New budgeting-pillar post: written and approved
- Budgeting Tips board had a gap: the only budgeting post (50/30/20)
  was intentionally left `pinApproved: false` to avoid a duplicate
  pin on that board (it was already posted manually with a Canva
  image). Decided to write a second, unique budgeting post rather
  than re-approve the duplicate.
- Wrote `how-to-make-a-budget-for-beginners.md`, targeting the next
  queued keyword ("how to make a budget for beginners"). Marked
  `published` in `content-pipeline/keyword-queue.json`. PR #7.
- Approved its pin (`pinApproved: true`), regenerated with the new
  icon template, rebuilt to regenerate
  `public/pinterest-feed-budgeting.xml` — now has 1 item. PR #9.
- The 50/30/20 post stays unapproved on purpose — unchanged decision.

### Pinterest: all 7 pillar feeds now have live content
- Feed URLs (paste into each board's RSS connection to revalidate):
  - `https://moneymattersdaily.money/pinterest-feed-app-comparisons.xml`
  - `https://moneymattersdaily.money/pinterest-feed-budgeting.xml`
  - `https://moneymattersdaily.money/pinterest-feed-credit.xml`
  - `https://moneymattersdaily.money/pinterest-feed-investing-basics.xml`
  - `https://moneymattersdaily.money/pinterest-feed-news-trends.xml`
  - `https://moneymattersdaily.money/pinterest-feed-saving.xml`
  - `https://moneymattersdaily.money/pinterest-feed-travel-finance.xml`
- Budgeting Tips was the only board still showing "no items" going
  into this session; it now has content like the other six.

### Open item: footer social links never verified against real handles
- `pinterest.com/moneymattersdaily` and `twitter.com/moneymattersdly`
  in the footer were written as placeholder guesses before either
  account existed. Pinterest account is now real and claimed — the
  footer URL should be checked against the actual handle and
  corrected if it doesn't match. Twitter is parked (see below), so
  its footer link is a dead/unconfirmed link in the meantime — worth
  deciding whether to remove it or leave it as a placeholder.

## 2026-08-18 (still later) — X signup retried, same silent block

- Retried X/Twitter signup using `contact@moneymattersdaily.money`.
  Flow proceeded past the earlier app-download wall this time and
  showed the "enter the code we sent you" screen — but no email ever
  arrived. Confirmed via Gmail search: nothing from Twitter/X in
  Inbox or Spam, over a 7-day window.
- Ruled out a mail-delivery problem: Pinterest and Canva verification
  codes both arrived instantly and cleanly to the same address the
  same day, and a manual test send (teredatrades@gmail.com →
  contact@) delivered in seconds right after the second "Send again"
  attempt on X's side.
- Tried both mobile web and the native X app — same outcome on both,
  so it's not a web-vs-app difference. Reads as a fraud/anti-bot flag
  on the domain, device, or network rather than the entry point.
- **Decision: park X again**, unchanged from the earlier call.
  Nothing suggests more retries change the outcome right now. Revisit
  later once the domain has more sending/site history — Pinterest is
  live, claimed, and already the working channel in the meantime.

## 2026-08-18 (later) — DKIM completed; decided against MX activation wizard

### DKIM: done
- Cooldown passed, key generated successfully in Google Admin
  (Gmail → Authenticate email). Added the `google._domainkey` TXT
  record in Namecheap with the full `v=DKIM1; k=rsa; p=...` value.
  Status flipped to "Authenticating email with DKIM" immediately,
  and Domains → Manage domains → Email setup status now shows
  **DKIM: Complete** and **SPF: Complete**.

### MX: still shows "Pending activation" — decided to leave it
- The Email setup status page shows current MX values already match
  Google's recommended values exactly, but status stays "Pending
  activation" with an "Activate Gmail" link.
- Clicked through the wizard to see what it actually does. Turns out
  it's not a simple confirmation — the final step ("Add Gmail
  activation code") asks to **delete the existing 5 MX records**
  (aspmx.l.google.com x5) and **replace them with a single new record
  pointing to SMTP.GOOGLE.COM**. This is a real DNS change, not a
  rubber-stamp step, despite how the flow is framed.
- **Decision: don't make this change.** Mail is already working —
  `contact@moneymattersdaily.money` sends/receives, SPF and DKIM are
  both Complete. Swapping working MX records for an unfamiliar
  single-record format risks a mail outage (propagation gap, typo,
  TTL delay) for a badge that isn't blocking anything real. Nothing
  in the project depends on this badge clearing.
- If revisited later, do it in a low-stakes window with time to
  verify mail still works afterward — not as a follow-through on an
  in-progress wizard.
- Left the "Users" confirmation screen from the wizard without
  proceeding — closed the tab, no changes made to MX records.

## 2026-08-18 — Social media setup: Pinterest claimed, X paused

### Platform strategy — Pinterest over X/Reddit/LinkedIn
- X signup doesn't strictly require a phone number, but its anti-bot
  detection gated new signup behind an app-download requirement; hit
  that wall directly. Standard workarounds (incognito, different
  browser/network) aren't guaranteed since the gate is
  fingerprint/IP-based. **Paused on X** rather than force it.
- Pinterest fits the planned content (budgeting templates, "save $X
  in Y months" graphics, infographics) better — it's a visual search
  engine where pins keep driving traffic long after posting, unlike
  X's short shelf-life.
- Reddit needs slow organic trust-building in subs like
  r/personalfinance before any self-promotion (bans otherwise), so
  it's not a quick "set up and post" channel. LinkedIn fits a
  professional/B2B angle, not casual consumer budgeting content.
- No phone number required for Pinterest signup.

### Pinterest Business account setup
- Signed up at pinterest.com/business/create using
  contact@moneymattersdaily.money (not a personal Gmail).
- Business type: **Content creator**. Country/region: kept as
  **Ethiopia** (actual operating location, no registered entity).
  Checked whether Ethiopia blocks Pinterest ads access — it's not
  restricted/banned, just outside the short list of countries with
  self-serve Ads Manager (~US, UK, Canada, Australia, NZ, France,
  Ireland, Germany, Austria, Spain, Italy). Kenya and UAE were
  checked as alternatives and neither is on that list either (UAE
  requires a Pinterest-approved ad partner agency, same bucket as
  Ethiopia) — so country wasn't changed just to chase ads access.
  Ads can be revisited later via a partner agency once organic
  content is established.
- Business goals selected: drive traffic to the site, create content
  to grow an audience, grow brand awareness. Brand focus category:
  **Education** (no dedicated Finance option). Onboarding path:
  **Showcase your brand**.

### Website verification
- Confirmed the site was actually live first (visited the domain
  directly, checked DNS propagation on whatsmydns.net, confirmed A
  records + CNAME in Namecheap).
- Claimed the domain via DNS TXT record (chosen over HTML tag/file
  upload since it could be done entirely in Namecheap). Verified
  successfully on the first attempt.

### X/Twitter re-test — confirmed hard app-only block
- Re-tested the email-signup gate in a different browser using
  Tor-powered incognito mode, to rule out a browser/IP fingerprint
  cause. Same result — still redirected to "Get the app to finish
  signing up using email," with only a QR code / App Store / Google
  Play, and no email option on web.
  Screenshot: `docs/images/x-signup-app-only-block.png`.
- The "Or sign up using a different method" fallback on that screen
  only offers phone signup, not a way to keep using email on web.
- Conclusion: this isn't a fingerprint/IP heuristic that a different
  browser or network can dodge — X currently requires the mobile app
  to complete email signup, full stop. Don't re-try browser-based
  workarounds; if X is picked back up, either sign up with phone on
  web or install the app just for the one-time verification step.

### Current status
- Done: Pinterest Business account created, goals/category set,
  website claimed and verified.
- Not yet done: creating boards (Budgeting, Saving, Debt Payoff,
  etc.), designing infographics in Canva, first pins.
- Paused: X/Twitter setup, blocked on the app-download gate — may
  revisit or skip in favor of a Pinterest-first approach.

### Next steps
- Create 5–8 Pinterest boards matching site content pillars.
- Design first infographics in Canva (2:3 ratio, 1000×1500px) —
  start with a budgeting template pin and a "save $X in Y months"
  graphic.
- Begin pinning consistently (3–5/week target), each linking back to
  a corresponding post on the site.

### Board + first-pin plan (drafted, not yet created)
Boards to create, matching site pillars:
- Budgeting Tips, Saving Money, Building Credit, Investing Basics,
  Budgeting App Reviews.

First 5 pins (one per live post, real links only):
- 50/30/20 Budget Rule → Budgeting Tips board →
  `/blog/50-30-20-budget-rule-explained`
- How Much Should You Have in an Emergency Fund? → Saving Money
  board → `/blog/how-much-emergency-fund`
- How to Build Credit From Scratch → Building Credit board →
  `/blog/how-to-build-credit-from-scratch`
- Index Funds Explained for Beginners → Investing Basics board →
  `/blog/index-funds-explained-for-beginners`
- Best Budgeting Apps Compared (2026) → Budgeting App Reviews board →
  `/blog/best-budgeting-apps-compared`

### Pinterest posting automation — planned, not built
Idea: a GitHub Action that auto-posts new pins via the Pinterest API
(v5, `POST /v5/pins`) instead of manual upload each time.
- Requires: a Pinterest developer app (developers.pinterest.com) and
  an OAuth token with `pins:write` + `boards:read` scopes. Trial-tier
  access is enough since it only ever posts to our own account (no
  Pinterest app-review process needed for that).
- Token would live as a GitHub Actions secret on this repo.
- Real gap: pin images are still manually designed in Canva
  (deliberate — avoids the stock-photo/AI-templated look). Two
  options once boards/pins above are live:
  - **Semi-auto (do this first):** finish a pin image in Canva, drop
    it in the repo (e.g. `docs/pinterest-pins/`), Action picks it up
    and posts automatically with the right board/title/link.
  - **Full-auto:** Action also generates the image from the site's
    own `PillarIcon.astro` style — more setup, and risks drifting
    into the generic-template look the project actively avoids.
- Not started. Do the manual boards/pins above first before building
  this.

## 2026-08-18 — HTTPS fix, site polish, 3 new posts, contact email

### "Not secure" warning fix
- Site was showing "Not secure" in the browser despite `public/CNAME`,
  DNS, and the Actions deploy all being correct. Root cause: GitHub's
  `/pages` API showed no `https_certificate` field at all and
  `https_enforced: false` — SSL cert issuance had silently never
  triggered, even though DNS had verified.
- Fix: cleared the custom domain field in Settings → Pages, waited,
  re-entered `moneymattersdaily.money`. This forces GitHub to re-run
  its domain check, which kicked off Let's Encrypt cert issuance
  (confirmed via API: `https_certificate.state: "approved"`, valid to
  2026-11-16, covering both root and `www`). Then checked "Enforce
  HTTPS" once the checkbox became available. Resolved.

### "Looks unfinished" — site polish
Diagnosis: matched what NOTES already flagged as the main blocker —
thin content (2 posts), no visual hierarchy, 3 of 5 pillars completely
empty ("no posts yet"). Fixed in order of impact:

- **Post pages (`[slug].astro`)**: added a pillar tag, a byline ("By
  MoneyMattersDaily Editorial"), computed reading time, and a "Keep
  reading" related-posts section (same-pillar posts first, then
  others). Why: cheap trust/E-E-A-T signals, and related-posts gives
  readers/crawlers more internal links per page.
- **Homepage (`index.astro`)**: latest post now gets a hero/featured
  treatment (bordered card, pillar tag, bigger title, CTA) instead of
  being visually identical to older posts in a flat list. Why: a flat
  list of same-weight links was the biggest single reason the site
  read as a template rather than an edited publication.
- Fixed a whitespace bug in the byline where Astro was collapsing the
  space between the date and the reading-time separator — replaced
  implicit whitespace with an explicit `{' · '}` expression.

### Three new posts (filled the 3 empty pillars)
Credit, Investing Basics, and App Comparisons had zero posts — worse
for "feels unfinished" than any styling issue, since visiting those
nav items showed a bare "no posts in this pillar yet" message.
- `how-to-build-credit-from-scratch.md` (credit)
- `index-funds-explained-for-beginners.md` (investing-basics)
- `best-budgeting-apps-compared.md` (app-comparisons) — checked
  current app landscape/pricing via web search before writing, since
  Mint shut down in 2024 and app pricing changes; noted pricing is
  approximate and to verify before signing up, per the "don't guess,
  say so" standard from the earlier "feels AI-generated" discussion.
- Marked all three `published` in `content-pipeline/keyword-queue.json`.
- All 5 pillars now have at least one live post. Build verified clean
  (`npm run build`, 14 pages, no errors) before pushing to `main`.

### Contact email: `contact@` not `hello@`
- Decided on `contact@moneymattersdaily.money` over the originally
  planned `hello@` — reads as the standard, expected address for a
  site's general contact page without implying team size (unlike
  `team@`) or scope-limiting to press/content (unlike `editorial@`),
  which matters since the site is deliberately kept unbranded/separate
  from TeredaTrades' identity.
- Set up as a Google Group (not a licensed user, to avoid cost):
  name "MoneyMattersDaily Contact", email
  `contact@moneymattersdaily.money`, description "Contact form/inbox
  for moneymattersdaily.money — forwards to the site's editorial
  contact.", owner added: the existing TeredaTrades mailbox.
- Access type had to be switched from the "Public" preset to
  **Custom**, specifically checking the **External** column on the
  "Who can post" row. Default presets don't allow non-Workspace
  senders to post — since site visitors emailing in are external by
  definition, mail would otherwise bounce.
- **Note:** `/contact` page and footer still reference `hello@` —
  need to update both to `contact@` (not yet done).

### Deliverability: test email landed in spam
- First test send (from an outside Gmail account) did arrive, but in
  Spam, not Inbox — expected for a domain with no sending reputation
  yet. Marked "Not spam" on the test message.
- Checked Email setup status in Google Admin: SPF and DKIM both showed
  "Missing" (MX showed "Pending activation" but mail was already
  flowing, so that badge appears to lag actual status).
- Added SPF manually as a TXT record on `@` in Namecheap:
  `v=spf1 include:_spf.google.com ~all` — this is Google's fixed,
  domain-agnostic recommended value, safe to type manually rather than
  copy from the (truncated-in-UI) recommended-value column.
- DKIM is domain-specific (a generated key), so it has to come from
  Google Admin → Authenticate email, not typed manually. First attempt
  failed — cause: Google enforces a 24–72 hour cooldown after Gmail is
  first enabled on a domain before a DKIM key can be generated, and
  Gmail was only enabled on this domain the day before (2026-08-17).
  **Open item: retry DKIM generation after the cooldown passes**, then
  add the resulting TXT record to Namecheap.
- Also caught and corrected a wrong-domain mistake before it caused
  damage: the Authenticate Email page defaults to whichever domain was
  last selected (was `teredatrades.com`) — switched to
  `moneymattersdaily.money` before generating anything, to avoid
  touching teredatrades.com's existing DKIM setup.

### Open items (carried over + new)
- ~~Update `/contact` page and footer from `hello@` to `contact@`.~~
  Done 2026-08-18 — only `/contact` referenced it (footer doesn't link
  an email directly); updated and pushed.
- Retry DKIM key generation for moneymattersdaily.money once past the
  24–72hr post-Gmail-activation cooldown (Gmail enabled 2026-08-17, so
  should be clear sometime 2026-08-18 evening through 2026-08-20).
- MX still shows "Pending activation" badge in Google Admin despite
  mail delivery already working — worth rechecking once DKIM is done,
  may just resolve itself.
- Twitter/Pinterest footer links still placeholders (carried over,
  unchanged).
- Still just 5 posts total — keep publishing from
  `content-pipeline/keyword-queue.json` before applying to ad networks
  (carried over, unchanged).

---

## 2026-08-17 (later still) — Images + second post

### Images
- Added `PillarIcon.astro` — 5 hand-drawn line icons (one per pillar:
  budgeting, saving, credit, investing-basics, app-comparisons), single
  accent navy (#1f3a5f) via `currentColor`. Wired into main nav, pillar
  page headings, and homepage post-list badges.
- Deliberately avoided stock photos — no attribution overhead, keeps
  the "plain and credible" identity from the README, avoids the
  generic-stock-photo look that also reads as unfinished/AI-templated.
- Added `BudgetDonut.astro` — a functional (not decorative) donut chart
  illustrating the 50/30/20 split, injected into that specific post via
  a small slug→illustration map in `[slug].astro`. Chose this over MDX
  so post content stays plain markdown, matching the README's
  intentionally simple no-pipeline process. Future posts needing a
  custom illustration follow the same pattern (add to the map).

### Second post
- Published `how-much-emergency-fund.md` (saving pillar) — chose this
  over the next-in-queue budgeting keyword to give the homepage pillar
  diversity with only two live posts.
- Deliberately varied structure vs. the first post (income-stability
  scenarios instead of a bucket list) and included an explicit
  point of view (the two-income case is called out as the one place
  going under the "standard" 3-6mo advice is defensible) rather than
  hedging every claim — per the "feels AI-generated" discussion earlier
  in this project. Cross-links to the 50/30/20 post for the "needs"
  baseline number.
- Marked the keyword `published` in `content-pipeline/keyword-queue.json`.

### Open items (carried over)
- `hello@moneymattersdaily.money` still needs setup as a forwarding
  group/alias (not a paid user).
- MX verification in Google Admin still pending — recheck later.
- Footer social links (Twitter, Pinterest) still placeholders.
- Two posts live now — still thin for ad-network application; keep
  publishing before applying to Adsterra/PropellerAds.

---

## 2026-08-17 (later) — Google Workspace email setup for the domain

### What we did
- Added `moneymattersdaily.money` to the existing TeredaTrades Google
  Workspace account as a **secondary domain** (not user-alias domain).
  Reasoning: user-alias ties the address directly to
  `mike@teredatrades.com` (same underlying identity, defeats the
  unbranded-separation goal). Secondary domain lets us create a
  genuinely separate-looking address.
- **Cost note**: adding the secondary domain itself is free either way.
  Cost only appears if you create a brand-new *licensed user* on it. To
  avoid that, the plan is to set `hello@moneymattersdaily.money` up as a
  **group/alias that forwards to the existing mailbox**, not a new paid
  user — this part is not yet done (see open items).
- Domain ownership verified via TXT record
  (`google-site-verification=...`) added in Namecheap Advanced DNS,
  alongside the existing SPF TXT record — multiple TXT records on `@` is
  fine, no conflict.
- Gmail/MX activation: Namecheap's Host Records "Type" dropdown does NOT
  list MX directly — it lives in the separate **Mail Settings** section
  further down the Advanced DNS page. Selected the **"Gmail"** preset
  there (instead of manually entering an MX record), which
  auto-configures the correct MX record server-side non-visibly in the
  Host Records table.
- Google's live MX verification check failed on first attempt
  ("Unable to verify at the moment") — this is expected/normal, MX
  propagation is slower than the TXT check. Clicked "Do this later"
  rather than retrying repeatedly; nothing else (site, domain
  verification, DNS) is blocked by this. Re-check later via Admin
  console → Account → Domains → Manage domains.

### Investigated: is this the same issue as teredatrades.com's search-indexing problem?
Checked against the previously diagnosed root cause for teredatrades.com
(GitHub Pages SSL cert stuck because Cloudflare's proxy served its own
IPs instead of GitHub's, breaking the ACME challenge). **Not the same
issue here** — verified `moneymattersdaily.money` resolves directly to
GitHub Pages' real IPs (185.199.108-111.153) with no proxy in front of
it, since DNS is managed plain through Namecheap. `pending_domain_unverified_at`
and `protected_domain_state` both clear on GitHub's side. The only thing
pending is normal SSL cert issuance time, not a structural DNS conflict.

### Resolved: "Action required" email
The red "Action needed" badges in Google Admin's domain list (for both
teredatrades.com and moneymattersdaily.money) are just the MX-pending
status described above, not a new problem. Separately, a stale browser
tab titled "Action required: Verify your..." turned out to be the same
Namecheap WHOIS contact-verification email already completed earlier in
this session (same verification key) — no outstanding action, just an
old tab left open.

### Open items (carried over + new)
- `hello@moneymattersdaily.money` still needs to be set up as a
  forwarding group/alias (not a paid user) once the secondary domain
  finishes verifying.
- MX verification in Google Admin still pending — recheck later.
- Footer social links (Twitter, Pinterest) still placeholders — need
  real accounts before going live.
- Site still needs images and more posts with varied
  structure/voice — this is the main blocker before applying to
  Adsterra/PropellerAds, more than any remaining DNS/email task.

---

## 2026-08-17 — Deployment + ad-readiness review

### Deployment
- Domain `moneymattersdaily.money` registered via Namecheap.
- Hosting: **GitHub Pages** (not Netlify) — the TeredaTrades Netlify team is
  currently on paused operational credits (production deploys blocked), and
  Pages has no billing/credits system to run into. Tradeoff accepted: no
  per-PR preview deploys, no built-in forms/redirects (irrelevant, site is
  fully static).
- Repo made **public** (required for Pages on a free GitHub plan). Full
  history scanned first — no secrets/keys/tokens found, safe to flip.
- `.github/workflows/deploy.yml` — builds with `npm ci && npm run build`,
  deploys `dist/` via `actions/deploy-pages`. Node pinned to **22** (matches
  `package.json` engines: `>=22.12.0` — a Node 20 pin caused the first
  deploy attempt to fail at the build step).
- `astro.config.mjs` — added `site: 'https://moneymattersdaily.money'` for
  correct canonical URLs / sitemap.
- `public/CNAME` — contains `moneymattersdaily.money`, sets the custom
  domain on GitHub's side automatically.
- DNS (Namecheap Advanced DNS): 4x A record on `@` → GitHub Pages IPs
  (185.199.108.153 / .109.153 / .110.153 / .111.153), 1x CNAME on `www` →
  `teredatrades.github.io`. Old parking-page CNAME and domain redirect
  removed (would have conflicted). Parking page toggle turned off.
- Domain contact (WHOIS) verification completed — was flagged ALERT,
  now ACTIVE.
- Live at `http://moneymattersdaily.money/`. HTTPS cert auto-provisions
  once DNS is verified — check Settings → Pages → Enforce HTTPS once
  available.

### Ad-network readiness review
Discussed before applying to PropellerAds/Adsterra (per README, the two
best fits for a zero-traffic start):

- **Timing**: no hard traffic minimum on Adsterra/PropellerAds, but
  approval odds and payout quality improve substantially around ~5,000+
  monthly visitors and a site that reads as actively maintained, not a
  shell. Realistic minimum: 4-8 weeks of consistent publishing + organic
  traffic, longer for finance (YMYL) since Google is slower to trust new
  sites in this niche. Media.net / Infolinks (saved for later per README)
  are pickier than this.
- **Current state honest take**: not ready yet. One post, no images, no
  author/trust signals, no way to contact anyone — reads as unfinished to
  both manual ad reviewers and readers.
- **Language toggle**: decided against, for now. Downsides outweigh
  upside at this stage — translation accuracy risk for financial terms,
  SEO risk if implemented without hreflang/separate URLs, and no evidence
  of non-English demand yet. Revisit only if traffic data shows it.
- **Trust/E-E-A-T pages added this session**: `/about`, `/contact`,
  `/disclaimer` (financial disclaimer + privacy/cookies note), nav +
  footer links to all three, plus footer social placeholders.
- **"Feels AI-generated" fix**: not a tooling problem — an editorial one.
  Plan: more specificity/numbers per post, vary post structure instead of
  one repeated template, keep an actual point of view instead of hedging
  both sides, add "last updated" dates and occasional post revisions.

### Open items / not yet done
- Footer social links (Twitter, Pinterest) are **placeholders pointing to
  handles that don't exist yet** — need real accounts created, then swap
  in the actual URLs (a dead social link is worse than none).
- Contact email `hello@moneymattersdaily.money` is not yet a working
  inbox — needs Namecheap Private Email or a forwarding rule set up.
- Add images (stock or simple SVG icons) — site is currently text-only.
- Write more posts with varied structure/voice before applying to ad
  networks.
- HTTPS enforcement pending cert auto-provision (check back in Pages
  settings).

### 2026-09-26 — Published today's post
- Published "Best Banking Apps for Australians Compared (2026)" (app-comparisons
  pillar, keyword "best banking apps for Australians compared" marked published
  in keyword-queue.json). Compares Up, ING, UBank, Macquarie, and the Big Four
  on fees, savings-rate conditions, and app features; worked example shows what
  a single missed bonus-rate condition costs vs an unconditional account.
- Generated pin (table visual: no-conditions/best-app/highest-rate rows) and
  in-post hero banner; both committed to public/pins and public/heroes.
- Generated X draft (link-in-first-reply format) in content-pipeline/x-drafts.md.
- Local build verified clean (55 pages) before pushing. Commit fa5a347.
