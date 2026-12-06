# ChessMaster: Monetization Models, Platform Economics and Benchmark Metrics (iOS, Android, Roblox)

Research date: December 2026. Method note: the sandbox network blocked direct page fetches (about.roblox.com, revenuecat.com, gamigion.com failed DNS), so findings below rest on search-result extracts of the cited pages. Figures should be spot-checked against the primary page before publication. Third-party estimates are flagged as such.

## 1. How chess and puzzle/brain games make money (subscription vs IAP vs ads vs hybrid; Chess.com, Lichess, ChessKid, Chessable)

### Takeaway
The category leader (Chess.com) is subscription-first with ads a minor and growing secondary line. Lichess shows the donation-funded nonprofit alternative. For a new entrant, the market evidence points to a freemium game with a subscription tier for "improvement" features (analysis, lessons, unlimited puzzles), plus rewarded or interstitial ads for non-payers, which is a hybrid model.

### Cited Findings
- Chess.com's mobile app reported ~8M mobile-only DAU. Ads are "very minimal," so app revenue is essentially all subscriptions. The app hit record revenue about 16 years after launch (April 2025, paywalled podcast-companion piece, author estimates). — [Gamigion](https://www.gamigion.com/chess-com-app-record-revenue-after-16-years/)
- GameRefinery: Chess.com mobile is monetized through paid subscription plans and has 10M+ active players (no revenue total given). — [GameRefinery](https://www.gamerefinery.com/checkmate-discussing-the-rise-of-chess-games-on-mobile/)
- Chess.com had 267M+ members as of June 30, 2026, per its own board report. — [Chess.com Q2 2026 board report](https://www.chess.com/board-reports/2026-q2); earlier 250M milestone — [Chess.com](https://www.chess.com/news/view/chesscom-reaches-250-million-members)
- Chess.com revenue and paid-subscriber estimates are all third party and conflict. Paying subscribers are put at 1.5M, ~2M, or ~1.95M. Revenue is put at ">$100M/yr", "$150M with ads ~10%", "$150–220M ARR 2024–25" (unofficial due-diligence page, ~88% subscriptions), or "$500M" (low-quality claim). The company is private and has no filings. — [Sherwood News](https://sherwood.news/culture/how-the-chess-com-empire-makes-more-than-usd100m-a-year/); [unofficial DD report](https://md-chess-com-ddreport.pages.dev/); [Pulse (ads push)](https://www.pulse.bot/digital-marketing/news/chesscom-surpassed-250-million-users-and-is-launching-a-new-advertising-gambit-e8af1591-21c3-4e7b-abff-3eb21dc09ca1/)
- Chess.com tiers are Gold, Platinum and Diamond, plus a Family plan, all with a free trial. Only Platinum and Diamond get unlimited game reports. Diamond adds unlimited Chess Mentor. — [Chess.com Help: Premium plans](https://support.chess.com/en/articles/8562418-what-are-the-differences-between-membership-types); [Free trial](https://support.chess.com/en/articles/8594490-is-there-a-free-trial)
- Chess.com prices: no official 2026 price list was retrievable. Chess.com changed prices for new members on Sept 1 (increases in some countries, decreases in more; year not confirmed). Older community figures list Gold $29/yr, Platinum $49/yr and Diamond $99/yr (undated). A reseller lists $29 / $39 / $54.90 per year (unofficial). — [Chess.com: Prices changing](https://www.chess.com/article/view/prices-changing); [Chess.com blog (community)](https://www.chess.com/blog/Pipercody/the-new-prices-and-memberships); [reseller page](https://jaideepass.pages.dev/guides/chess-com-premium-discount-2026)
- Lichess is a nonprofit funded overwhelmingly by user donations (Patron). The last confirmed figure is FY2021 donations of EUR 552,701. December 2025 set a record for the most donations in a single month. — [Lichess 2022 update](https://lichess.org/blog/Y7C2yxAAAFBcUm6w/lichess-end-of-year-update-2022); [Lichess end-of-year 2025](https://lichess.org/@/Lichess/blog/lichess-end-of-year-update-2025/YRiNKoaQ); [About Lichess](https://lichess.org/about)
- ChessKid Gold (UK reseller pricing): £42 per kid for 1 year, £67 for 2 years, £89 for 3 years. School-partner discount is £20/yr. ChessKid runs periodic 20%-off annual promos. — [chess.co.uk](https://chess.co.uk/pages/chesskid); [Chess in Schools UK](https://www.chessinschools.co.uk/chesskid-upgrade-form); [ChessKid promo](https://www.chesskid.com/learn/articles/back-to-school-chess-membership)
- Competitor World Chess (listed) reported H1 revenue of ~$1.1M, which suggests how small non-leader chess platforms are. — [Vox Markets](https://voxmarkets.com/articles/world-chess-h1-revenue-stable-at-1-1m-eyes-growth-after-2-3m-fundraise-e2cfb63)
- RevenueCat 2025: "impulse-driven categories like Gaming ... see lower conversion rates." 2026 coverage reports that 9% of newly launched gaming subscription apps hit $10K MRR, which it calls the strongest category at that milestone. — [RevenueCat SOSA 2026 (search extract)](https://www.revenuecat.com/state-of-subscription-apps-2026-gaming); [ppc.land](https://ppc.land/the-app-middle-class-is-dying-and-revenuecats-data-shows-exactly-how-fast/)

### Inferences
- Chess audiences have accepted paying for improvement tools: annual subscriptions priced roughly $29–$99/yr, with a trial. A new app can't match Chess.com's network effects (matchmaking pool), so the paywall should sit on single-player value (bots, puzzles, lessons, analysis) rather than on online play.
- Ads are tolerated as a secondary line. Even Chess.com is leaning into advertising, but the leader's economics are about 85–90% subscription.

### Gaps
- No Naavik analysis of Chess.com mobile revenue was found. Appfigures and Sensor Tower pages for Chess.com showed no extractable numbers.
- There is no official 2025–2026 US Chess.com price list, no current USD ChessKid price, and no Chessable course-sales data (Chessable is owned by Play Magnus/Chess.com; course prices and author royalty splits were not found in this pass).
- No Lichess 2024–2025 totals in euros.

## 2. Apple and Google fees 2025–2026 and a small developer's take rate

### Takeaway
On a typical small-developer setup using in-store billing, expect to keep about 85% of gross on iOS (Small Business Program at 15%, and 15% on subscriptions after year one) and roughly 80–90% on Google Play under the 2026 fee overhaul (20% IAP / 15% new installs for opt-in / 10% subscriptions, plus a 5% billing fee if using Play Billing). US link-outs to web payment are legal on iOS, but the permitted Apple commission was still being litigated in 2026. Web checkout also has its own costs (~3%+ payment processing, lower conversion).

### Cited Findings
- Apple EU overhaul (announced Aug 18, 2026, effective Oct 1, 2026). The standard EU commission drops from 30% to 26%. The per-install Core Technology Fee is replaced by a 5% Core Technology Commission for alternative-marketplace and web distribution. EU link-outs pay 15% on sales within 7 days of the tap. Small Business Program members, and auto-renewing subscriptions after their first year, pay 15%, or 10% with alternative payments or link-outs (eligibility details vary by report). — [MacRumors](https://www.macrumors.com/2026/08/18/eu-app-store-fee-change/); [The Next Web](https://thenextweb.com/news/apple-eu-app-store-fees-dma-core-technology-commission); [Apple Newsroom](https://apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union); [eWeek](https://www.eweek.com/news/apple-app-store-fees-emea-eu/)
- US (Epic v. Apple): In Dec 2025 the Ninth Circuit upheld the contempt finding. It held that Apple's 27% commission on linked-out purchases violated the injunction, but called a total ban on any commission overbroad. Apple may charge a commission tied to genuinely necessary costs, and the court remanded to set it. — [9to5Mac](https://9to5mac.com/2025/12/11/apple-defeats-ban-on-charging-commission-on-linked-out-purchases-from-ios-apps/); [Engadget](https://www.engadget.com/big-tech/apple-mostly-loses-its-appeal-in-epic-games-case-235509557.html)
- In April 2026 the Ninth Circuit lifted its stay, so the zero-commission link-out regime stays in force while Judge Gonzalez Rogers determines what, if any, commission Apple can charge. — [MacRumors](https://www.macrumors.com/2026/04/29/epic-games-wins-reversal-app-store-fee-battle/)
- Conflict: one report says Apple introduced a 15% US link-out commission, while another says Apple is still seeking court approval to charge any US link-out fee. There is no US equivalent of the EU Core Technology Commission. — [Search extract summarizing digitec / 9to5Mac Aug 2026 coverage](https://9to5mac.com/2026/08/20/apples-long-running-app-store-battle-with-the-eu-appears-to-finally-be-over/?extended-comments=1)
- Google Play (Mar 2026 announcement, following the Epic settlement of Mar 4, 2026). The IAP service fee drops to 20%. Opt-in program developers pay 20% on existing installs and 15% on new installs. Recurring subscriptions pay 10%. Using Google Play Billing adds a separate market-specific billing fee of 5% in the US, EEA and UK. US developers in the external-links and alternative-billing programs must report transactions and pay fees starting Oct 1, 2026. — [Android Developers Blog, Mar 2026](https://android-developers.googleblog.com/2026/03/a-new-era-for-choice-and-openness.html?hl=zh_CN); [Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/15582165?hl=en)

### Inferences
- Illustrative net per $9.99 monthly subscription. iOS Small Business: ~$8.49 net (15%). Google Play 2026: 10% service + 5% billing ≈ $8.49 net, nearly identical. Both are before payment-processor-free web flows. Web checkout via a US iOS link-out could net ~$9.40–$9.60 (Stripe-like ~3–6%), but only if Apple's remanded commission stays near zero, and with conversion leakage.
- For a first-dollar indie, staying on native IAP is simplest. Fee differences of 5–10 points matter far less than conversion.

### Gaps
- No primary Apple US doc confirmed in this pass. The Small Business Program (15% for developers under $1M/yr proceeds) and year-two subscription 15% are standard Apple terms, but here they are corroborated only via EU coverage.
- The final remanded US link-out commission is unknown as of this research.
- Google's legacy US structure (15% on first $1M) and how it interacts with the new tiers was not confirmed.

## 3. Roblox monetization and DevEx (2025–2026)

### Takeaway
Roblox creators earn Robux from game passes, developer products, in-experience subscriptions, private servers, Creator Rewards (which replaced Premium Payouts in July 2025) and rewarded video ads, then cash out via DevEx. The base rate is $0.0038/Robux after a Sept 2025 8.5% increase. A 42% higher rate (~$0.0054/Robux) applies from June 8, 2026 to qualifying spend by age-checked US 18+ players in R15-avatar games. Payout distribution is extremely skewed: the median DevEx creator earns about $1,500/yr.

### Cited Findings
- Sept 2025: DevEx rate raised so creators earn 8.5% more when cashing out. — [PocketGamer.biz](https://www.pocketgamer.biz/roblox-creators-will-now-earn-85-more-from-developer-exchange); [Business Wire](https://www.businesswire.com/news/home/20250905587466/en)
- April 2026 announcement: a 42% higher DevEx rate on spend by age-checked US players 18+, effective June 8, 2026. It covers game passes, Robux subscriptions, select in-game items and private servers, in games using R15 avatars. Rate moves from $0.0038 to $0.005396 per Robux (TubeFilter calculation). Roblox says the 18–34 audience grows 50%+ YoY and monetizes better than under-18s. — [Roblox Newsroom](https://about.roblox.com/newsroom/2026/04/roblox-fuels-high-fidelity-games-over-18-players-increases-qualifying-devex-rate-42); [TubeFilter](https://www.tubefilter.com/2026/05/01/roblox-hikes-developer-earnings-by-42-but-only-if-they-make-games-aimed-at-adults/); [Nasdaq/Zacks](https://www.nasdaq.com/articles/roblox-raises-creator-payouts-will-margins-face-pressure-2026)
- Premium Payouts (Engagement-Based Payouts) ended July 24, 2025 and were replaced by Creator Rewards. Creator Rewards pays a daily engagement reward (to the first three experiences an Active Spender spends time in each day) plus an audience-expansion reward, uncapped. Roblox says 2x as many experiences earn 5+ Robux versus the old system. — [DevForum: Introducing Creator Rewards](https://devforum.roblox.com/t/introducing-creator-rewards-earn-more-by-growing-the-community/3777628); [DevForum: Creator Rewards is Live](https://devforum.roblox.com/t/creator-rewards-is-live/3838257); [Roblox Wiki](https://roblox.fandom.com/wiki/Engagement-Based_Payouts)
- In-experience subscriptions: Roblox says creators who add them increase revenue by 7%. — [DevForum](https://devforum.roblox.com/t/increased-payouts-for-subscriptions-within-experiences/2963619)
- Roblox Plus (April 2026) is a new player subscription giving in-game purchase discounts, with creator protections so developers still get full payouts. Premium closed to new sign-ups. — [Roblox Newsroom](https://about.roblox.com/newsroom/2026/04/introducing-roblox-plus-subscription); [TubeFilter](https://tubefilter.com/2026/04/13/roblox-plus-creator-payouts)
- Rewarded video ads opened to all ads-eligible creators on Feb 18, 2026. Eligibility: 13+, ID-verified, public game with 2K+ unique monthly visitors. Earnings = EPM × impressions. Roblox expects rewarded video to be up to ~3% of earnings initially. A third-party estimate puts eCPM at $6–12 (low reliability). — [DevForum](https://devforum.roblox.com/t/rewarded-video-ads-are-now-available-to-all-ads-eligible-creators/4063278); [Creator Docs](https://create.roblox.com/docs/en-us/production/promotion/rewarded-video-ads); [Roblox/Google partnership](https://corp.roblox.com/newsroom/2025/04/roblox-scales-video-ads-partners-with-google); [rolearn.dev (third party)](https://rolearn.dev/trend-reports/roblox-monetization-trends-devex-creator-rewards)
- Payout distribution: >$1B DevEx paid Mar 2024–Mar 2025 (+31% YoY), with the top 1,000 averaging ~$1.1–1.3M. In the 12 months to Jun 30, 2026, ~$1.7B was paid (+~50%). Top 10 averaged $65.7M, top 100 $10.8M, top 1,000 $1.4M, and the median DevEx participant earned ~$1,500 (2024 median: $1,575 across 24,500+ participants). — [Roblox Economic Impact Report 2025](https://about.roblox.com/newsroom/2025/09/roblox-annual-economic-impact-report); [TechSpot](https://www.techspot.com/news/113855-roblox-top-creators-making-65-million-year-while.html); [Dexerto](https://www.dexerto.com/roblox/robloxs-top-creators-average-65-7-million-a-year-but-most-make-far-less-3408675/); [IBTimes](https://www.ibtimes.co.uk/roblox-top-creators-devex-payouts-2026-1819403)

### Inferences
- Effective creator take on Robux spend is low. Players buy Robux at roughly $0.01 each (US retail), the creator keeps ~70% of a game-pass sale (standard Roblox share, not re-verified here), and DevEx converts at $0.0038. That leaves roughly 25–27% of player dollars to the creator, rising to ~37–38% under the 18+ US rate.
- Example: 1M Robux of creator earnings → $3,800 at base DevEx, or ~$5,400 at the 18+ rate.
- A chess experience skews toward an older, puzzle-minded audience, so the 18+ rate could be material, but only with R15 avatars and age-checked players.
- The median DevEx outcome (~$1,500/yr) is a realistic "it worked a bit" scenario for a niche game. Most experiences never reach DevEx minimums.

### Gaps
- No verified current Roblox marketplace fee for game passes or developer products (commonly cited as 30% to Roblox) and no DevEx minimum threshold were retrieved this pass.
- No public revenue-per-visit or Robux-per-DAU benchmarks for mid-size experiences. Roblox exposes benchmark sets in Creator Analytics (see [DevForum: retention benchmarks](https://devforum.roblox.com/t/analytics-view-retention-by-acquisition-source-and-select-your-benchmark-set/4010157)), but no public numbers.

## 4. Retention, conversion, ARPDAU and ad eCPM benchmarks

### Takeaway
Board, card and puzzle games are the best-retaining mobile genres, while the overall median is weak: ~22% D1, ~4% D7, and 75% of games below 3% D28. Subscription conversion depends heavily on paywall design: hard paywall median D35 download-to-paid is 10.7% versus 2.1% freemium. US rewarded video eCPM is roughly $10–30.

### Cited Findings
- GameAnalytics 2025: Board, Card and Puzzle games show the highest short- and long-term retention. Overall medians are ~22% D1 and ~4% D7, with the top 10% at ~40% D1 and ~12% D7. 75% of projects have D28 below 3%. — [GameAnalytics 2025 benchmarks PDF](https://investgame.net/wp-content/uploads/2025/02/2025-GameAnalytics-Mobile-Gaming-Benchmarks.pdf); [Game Dev Reports summary](https://gamedevreports.substack.com/p/gameanalytics-mobile-gaming-benchmarks)
- GameAnalytics 2026 report: D1, D7 and D30 retention declined again in 2025. — [GameAnalytics 2026 mobile & PC benchmarks](https://gamedevreports.substack.com/p/gameanalytics-mobile-and-pc-game); [2026 retention PDF](https://investgame.net/wp-content/uploads/2026/01/2026-01-20-Mobile_retention_benchmarks_2026.pdf)
- Older (2019): hit Board, Card, Casino, Puzzle and Word titles can exceed 10% D28. — [GameWorldObserver](https://gameworldobserver.com/2019/07/01/gameanalytics-benchmark-stats)
- RevenueCat SOSA 2026, cross-category: hard paywall D35 download-to-paid median is 10.7% (top 10%: 38.7%) versus 2.1% for freemium. Median revenue per install at D14 is $2.32 (hard) vs $0.27 (freemium), and at D60 $3.09 vs $0.38. One-year retention is similar for both. Median D35 download-to-paid is 0.9% on Android versus 2.6% on iOS. One summary gives the hard paywall figure as 12.1% in 2025, a ~2-point decline. — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026/); [Airbridge](https://www.airbridge.io/en/blog/hard-paywall-vs-freemium-2026); [ppc.land](https://ppc.land/ai-apps-earn-41-more-per-user-but-churn-30-faster-revenuecat-finds/)
- Trial-to-paid (RevenueCat 2026): 42.5% median for trials of 17+ days versus 25.5% for trials of 4 days or less. Monthly plans: 40% / 46% / 47% / 44% for ≤4 / 5–9 / 10–16 / 17–32-day trials. Annual plans: 24% / 33% / 43% / 45%. Weekly: 22–24%. Median download-to-trial is 5.6% for non-AI apps. — [RevenueCat blog: free-trial length](https://www.revenuecat.com/blog/growth/free-trial-length); [RevenueCat 2026 trends](https://revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026)
- RevenueCat 2025: 82% of trial starts happen on install day. 95% of cancelling annual subscribers never return. — [SaaStr summary](https://saastr.com/the-top-10-learnings-from-revenuecats-state-of-subscription-apps-how-115000-mobile-apps-deliver-16b-in-revenue-whats-working-whats-quietly-killing-growth); [heise](https://heise.de/-11310636)
- US rewarded video eCPM, with sources conflicting. Figures cited: $16.49 Android / $19.63 iOS; $10–25 typical in 2026; Tenjin-cited $24.39 iOS / $30.25 Android; older ~$12–14. iOS is generally higher in North America. US rewarded is ~70% above the next country (Mintegral). — [Playio eCPM 2026](https://blog.playio.co/mobile-game-ecpm-benchmarks-2026); [Playio rewarded 2026](https://blog.playio.co/rewarded-ad-benchmarks-2026); [Appodeal Q4 2024](https://appodeal.com/wp-content/uploads/2025/03/Quarterly_Mobile_eCPM_Report_-_Q4_2024.pdf); [GamesBeat/Mintegral](https://gamesbeat.com/mintegral-2024-casual-gaming-report/)

### Inferences
- A chess or puzzle app can reasonably target D1 of 35–40% and D7 of 10–15%, about top-decile overall but in line with the best genres. Below the 22%/4% medians signals a product problem.
- Ad ARPDAU sketch: 3 rewarded views/DAU/day at $15 eCPM ≈ $0.045 per DAU. 1,000 US DAU ≈ $45/day ≈ $1,350/month from rewarded alone.
- Subscription math: 10,000 installs × 2.1% freemium D35 conversion ≈ 210 payers. Using the RevenueCat freemium RPI of $0.38 at D60, that's ≈ $3,800 by day 60 (before store fees).

### Gaps
- No 2025–2026 casual or puzzle ARPDAU benchmark from GameAnalytics, Unity or AppMagic was retrieved.
- No genre-specific (board/puzzle) D1/D7/D28 values from the 2025/2026 GameAnalytics PDFs were extractable via search snippets.
- No gaming-specific RevenueCat conversion or RPI. No Adapty numbers retrieved.

## 5. CAC/CPI benchmarks and LTV:CAC

### Takeaway
US puzzle CPI is high: ~$9.48 iOS and ~$4.81 Android (AppsFlyer, period unconfirmed), while global casual averages are far lower ($1.41 iOS / $0.14 Android, Liftoff). With freemium RPI around $0.27–$0.38 by D14–D60, paid US UA is clearly unprofitable for a new chess app. First revenue must come from organic, ASO, community or cross-promotion channels.

### Cited Findings
- AppsFlyer gaming benchmarks (page titled Q3 2026): US puzzle CPI is $9.48 on iOS and $4.81 on Android. — [AppsFlyer](https://www.appsflyer.com/?p=549948)
- Liftoff Casual Gaming Apps report (Feb 2024–Feb 2025, global): average casual CPI is $1.41 on iOS and $0.14 on Android. iOS CPI can be more than 4x Android in some genres. — [Game Dev Reports: Liftoff & Singular](https://gamedevreports.substack.com/p/liftoff-and-singular-casual-games); [European Gaming](https://europeangaming.eu/portal/latest-news/2025/04/29/181499/28-of-casual-game-installs-from-non-gaming-publishers-come-from-utility-apps-liftoffs-casual-gaming-apps-report-reveals/)
- Freemium median RPI is $0.27 at D14 and $0.38 at D60. Hard paywall RPI is $2.32 at D14 and $3.09 at D60 (RevenueCat 2026, all categories). — [Airbridge summarizing RevenueCat](https://www.airbridge.io/en/blog/hard-paywall-vs-freemium-2026)

### Inferences
- Even a hard paywall ($3.09 RPI at D60) is below US iOS puzzle CPI ($9.48), so 12-month LTV would need to be about 3x D60 for paid UA to break even. Treat paid UA as a later lever, after organic data proves LTV.
- The conventional rule of thumb is LTV:CAC ≥ 3:1 with payback inside 6–12 months. This is industry convention; no 2025–2026 report stating it was retrieved.

### Gaps
- No Adjust 2025–2026 or Liftoff board-game-specific CPI. The AppsFlyer table's exact period is unverified.
- No sourced LTV:CAC benchmark specific to games.

## 6. Realistic timeline and scale to first revenue (median vs top outcomes)

### Takeaway
Outcomes are power-law distributed. Only ~1.3% of 2025 mobile game launches (2,500 of ~190,000) passed 500K downloads in year one. The median Roblox DevEx creator earns ~$1,500/yr, while the top 1,000 average $1.4M. The first dollar is easy (any IAP or ad impression), but meaningful revenue ($10K MRR) is reached by only ~9% of new gaming subscription apps, which is the best-performing category.

### Cited Findings
- Moloco, via PocketGamer.biz: of ~190,000 mobile games released in 2025, only ~2,500 passed 500,000 downloads in year one. ARPPU for whale-driven titles rose 250% from month 1 to month 12, versus +25% for volume-driven titles. — [PocketGamer.biz](https://www.pocketgamer.biz/report-only-2500-of-190000-mobile-games-released-in-2025-surpassed-500000-downloads/); [Game Dev Reports: Moloco](https://gamedevreports.substack.com/p/moloco-how-the-best-mobile-games)
- The global mobile games market was flat at ~$82B in 2025 (+~1%). — [Outlook Respawn / Sensor Tower](https://respawn.outlookindia.com/gaming/gaming-news/mobile-games-82-billion-revenue-2025-sensor-tower-report)
- AppMagic studied 158 mobile games' path to their first $1M (2026 launch study; details not extracted). — [AppMagic](https://appmagic.rocks/research/mobile-games-first-million-2026)
- 9% of newly launched gaming subscription apps reach $10K MRR (RevenueCat 2026, via secondary coverage). — [ppc.land](https://ppc.land/the-app-middle-class-is-dying-and-revenuecats-data-shows-exactly-how-fast/)
- Roblox: the median DevEx participant earns ~$1,500 per 12 months, the top 1,000 average $1.4M, and the top 10 average $65.7M (12 months to Jun 2026). — [TechSpot](https://www.techspot.com/news/113855-roblox-top-creators-making-65-million-year-while.html)
- PC comparison: third-party median Steam release gross was ~$249 in 2025 (VG Insights estimate). — [rec0ded88 summary](https://rec0ded88.com/statistics/indie-game-sales/)

### Inferences
- Realistic first-year base case for an indie chess app with organic-only distribution: low thousands to low tens of thousands of installs, and first IAP or ad revenue within days of launch. Cumulative revenue is likely in the hundreds to low thousands of dollars, consistent with the medians above.
- Upside case: top-decile retention plus a featured placement or viral loop, which could put the app on the 9% path to $10K MRR within 12–24 months.
- Roblox can produce first Robux faster (game pass on day one), but cash-out requires accumulating enough Robux to meet DevEx eligibility.

### Gaps
- No clean median first-year revenue for indie mobile games was found. AppMagic's first-$1M timeline specifics (median months to $1M) were not extracted.
- No data on time-to-first-DevEx for new Roblox experiences.
