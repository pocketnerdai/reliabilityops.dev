# ChessMaster: Product Design, Retention Drivers and Competitive Landscape (Chess.com, Lichess, ChessKid, Play Magnus/Chessable, Chess Royale, Roblox chess)

> Method note (Dec 2026): direct page fetches of chess.com and lichess.org were blocked by this session's network allowlist, so the findings below come from search-result extracts of the cited pages, not full-page reads. Figures attributed to a URL should be spot-checked against the page before publication. Older (pre-2025) data is flagged.

## 1. Chess.com, Lichess and others (2025–2026): scale, growth, features, recent launches

### Takeaway
Chess.com is the dominant platform by far: 267M+ members and about 10.2M DAU in Q2 2026, plus a June 2026 private-equity investment from CVC. Its moat combines puzzles, bots, Game Review/AI coach and live-ops cosmetics. Lichess is the free, open-source challenger: it shipped its official mobile app in August 2025 and holds an open database of more than 7B rated games. Play Magnus appears to be in maintenance mode inside Chess.com, and Chessable continues as Chess.com's course product.

### Cited Findings
**Chess.com scale and growth**
- Chess.com passed 250M members in early 2026, up from 100M in Dec 2022. A secondary source dates the crossing to 27 Feb 2026. — [Chess.com News](https://www.chess.com/news/view/chesscom-reaches-250-million-members); [Altaroc](https://www.altaroc.pe/en/resources/news/chess-com-reunit-desormais-250-millions-dutilisateurs)
- Q2 2026 board report: 267M+ members as of 30 Jun 2026. 14.2M new accounts were created in Q2 2026, and 10.2M DAU played 2.5B games in the quarter. — [Chess.com Board Report 2026 Q2](https://www.chess.com/board-reports/2026-q2)
- A Q1 2026 board report also exists (not read). — [Chess.com Board Report 2026 Q1](https://www.chess.com/board-reports/2026-q1)
- CVC Capital Partners Fund IX agreed to invest in June 2026, with General Atlantic remaining a shareholder. Terms and valuation were not disclosed. Coverage cites more than 250M members and about 10M DAU. — [CVC](https://www.cvc.com/media/news/2026/cvc-capital-partners-invests-in-chess/); [PocketGamer.biz](https://www.pocketgamer.biz/cvc-capital-partners-invests-in-chesscom-to-support-global-growth); [GamesBeat](https://gamesbeat.com/?p=327772); [Latham & Watkins](https://www.lw.com/en/news/2026/06/Latham%20Advises%20CVC%20in%20Chess%20Investment)
- Subscriber and revenue figures **conflict** across secondary sources:
  - Subscribers: about 1.5M paying (2025 report) versus about 2M paying (2026 article). Diamond is cited at $119/yr.
  - Revenue: about $150M/yr in one source. Another says over $100M in 2022 and claims $500M "recent estimates", which is an outlier to treat with caution. CB Insights lists 2023 revenue at $100M.
  - The CEO reportedly targets "small eight figures or more" in additional ad revenue by end-2026.
  - None of these figures are audited. — [Angel Investors Network](https://angelinvestorsnetwork.com/private-equity/cvc-chess-com-digital-platform-pe-deal-2026); [CB Insights](https://www.cbinsights.com/company/chesscom/financials); [PE Insights](https://peinsights.substack.com/p/cvcs-fund-ix-backs-chesscom-joining)
- Chess.com publishes recurring "State of Chess" updates. The March 2026 update covered "Queen of Chess", Proctor and fair play, trust and safety, and the "Future of AI". The September 2026 update came after Carlsen repeated at the Esports World Cup. Details were not readable here. — [State of Chess Mar 2026](https://www.chess.com/news/view/2026-state-of-chess-march); [Chess.com update Sep 2026](https://www.chess.com/article/view/chesscom-update-september-2026)

**Chess.com AI coaching and features (2025–2026)**
- Coach and AI updates:
  - A May 2026 update round focused on Fair Play technology, AI coaching and a UI overhaul.
  - It added "Voice for Coach", which speaks move evaluations and suggestions in real time, and a Judit Polgar AI coach.
  - Source is a community blog on chess.com. — [Chess.com blog: Latest Update Guide](https://www.chess.com/blog/TheChessPhilospher/latest-chess-com-update-guide)
- "Play Coach" is an AI opponent that teaches during play.
  - Free users get 1 Coach game per month, and unlimited play requires Gold or higher.
  - Game Review grades every move and flags blunders and brilliancies, with AI-generated commentary on top of engine output.
  - The Basic (free) plan reportedly includes 1 full Game Review per day.
  - Source is a third-party review. — [MyChessPlan review 2026](https://mychessplan.com/chesscom-play-coach-review-2026-adult-improvers-coach-audit/); [MyChessPlan honest review](https://mychessplan.com/chess-com-play-coach-mode-honest-review-adult-improvers-2026/)
- "Choose your coach": celebrity-voiced coaches such as Magnus Carlsen and Hikaru Nakamura for Game Review and Play Coach. Announced around late 2025, so this predates 2026. — [Chess.com News](https://www.chess.com/news/view/choose-your-coach-on-chesscom); [GamesBeat](https://gamesbeat.com/chess-com-will-let-you-choose-your-ai-coach-based-on-celebrity-voices/)
- Chess.com's product director has outlined these future plans: full-game coaching summaries, training drawn from the user's own games, and more human-like bots. — [Naavik](https://naavik.co/digest/chess-the-everything-store/)

**Lichess**
- 2025 End of Year Update:
  - The open database holds more than 7B rated standard games under CC0.
  - The official mobile app was released on 8 Aug 2025 for iOS and Android.
  - A personalized "2025 Recap" launched on 17 Dec 2025.
  - More than 900k broadcast games are available, going back to 2020. — [Lichess blog: End of Year Update 2025](https://lichess.org/@/Lichess/blog/lichess-end-of-year-update-2025/YRiNKoaQ)
- I found no official site-wide user or game count for 2025. A figure of 21,402 players and 164,563 games refers only to the 2025 Winter Marathon event. — [Lichess blog](https://lichess.org/@/Lichess/blog/lichess-end-of-year-update-2025/YRiNKoaQ)
- Ratings use Glicko-2 with a rating deviation. Puzzles use the same system, with each attempt treated as a "game" versus the puzzle. A user blog disputes that the implementation is "true" Glicko-2. — [Lichess FAQ](https://lichess.org/faq); [Lichess Q&A volatility](https://lichess.org/qa/888/what-is-glicko-2-rating-volatility); [Toadofsky blog](https://lichess.org/@/Toadofsky/blog/lichess-ratings-are-not-glicko-2/x1bpwn38)
- Puzzle Storm solves as many puzzles as possible in 3 minutes, with rising difficulty. It is unrated and gives 1 point per puzzle. — [Lichess Puzzle Storm](https://lichess.org/page/storm); [Lichess blog: Puzzlers on the Storm](https://lichess.org/blog/YBCoVBUAANCqHhLv/puzzlers-on-the-storm)

**Play Magnus, Chessable, Chess Royale**
- Play Magnus Group and Chess.com:
  - Chess.com acquired Play Magnus Group in Dec 2022 for about $82.9M.
  - chess24 was shut down in Jan 2024.
  - The Play Magnus app is described (Sep 2026) as still available but receiving minimal updates.
  - Chessable "continues to operate and grow".
  - Source is a competitor's marketing page, so treat it with caution. — [Chessiverse vs Play Magnus](https://chessiverse.com/compare/chessiverse-vs-play-magnus); [Wikipedia: Play Magnus app](https://Www.Wikipedia.org/wiki/Play_Magnus_(mobile_app))
- App Store listings for Magnus Trainer and Chessable remain live. Chessable is listed under the Chess.com developer account. — [Magnus Trainer App Store](https://apps.apple.com/app/id1097863089); [Chessable App Store](https://apps.apple.com/br/app/chessable-learn-chess-online/id1523279049?l=en-GB); [Chess.com developer page](https://apps.apple.com/mm/developer/chess-com/id329218552)
- Chess Royale comes from SayGames, a hyper-casual publisher, not Play Magnus. It is free with IAP and a VIP subscription that removes ads and unlocks deck packs. One reviewer reports a recent decline in quality. I found no shutdown notice. — [Chess Royale App Store](https://apps.apple.com/us/app/id1434658250?l=en-us)

### Inferences
- Chess.com's DAU/member ratio is low (about 10M of 267M, or roughly 4%). Most "members" are dormant, so DAU is the competitive metric that matters, and the engaged core is very large and habitual: about 2.5B games per quarter is roughly 245 games per DAU per quarter.
- The 2025–2026 frontier at Chess.com is AI coaching layered on engine analysis: voice, personality coaches and in-game coaching. Freemium metering (1 review per day, 1 coach game per month) is how it converts users.
- Lichess's official mobile app (Aug 2025) raises the free-tier bar on mobile. A new entrant cannot compete on "free, unlimited, ad-free" alone.

### Gaps
- Could not read the board reports or State of Chess pages in full. Missing details include puzzle and lesson volumes, subscriber counts, Q3 2026 data and the exact 2026 launches.
- No official Lichess MAU or DAU for 2025–2026.
- No Sensor Tower or AppMagic download and revenue data was retrieved for Chess.com, Lichess, Chess Royale or ChessKid.
- No 2026 status for Chess Royale downloads or revenue.

## 2. Features credited with driving D1/D7/D30 retention and monetization

### Takeaway
Analyst write-ups credit Chess.com's retention to several mechanics:
- **onboarding through bots**
- **seasonal or limited-time bots and monthly challenges** that unlock cosmetics
- **short puzzle loops** that fit a daily habit
- a **paywall on depth**: more puzzles, harder bots, coaching

Public chess-specific D1/D7/D30 figures were not found. Genre benchmarks suggest puzzle/casual games reach about 28–32% D1, 9–12% D7 and 3.5–5% D30.

### Cited Findings
- Naavik's view of Chess.com:
  - It is "so good at onboarding new folks to the game and then retaining them".
  - Extra puzzles, more complex AI bots and coaching sit behind a paywall costing upwards of $10/month.
  - It frames Chess.com as an "everything store" for chess. — [Naavik: Chess.com, The Everything Store](https://naavik.co/digest/chess-the-everything-store/)
- Seasonal and live-ops mechanics:
  - Seasonal bots are limited-time themed AI opponents meant to give players a reason to return. January 2023's cat bots drew 120M games (older data).
  - In 2026, monthly challenges added repeat-play points that unlock permanent boards, pieces and profile decorations. — [Naavik](https://naavik.co/digest/chess-the-everything-store/)
- Naavik also analyzed Chess.com's mobile revenue growth ("100x'd mobile revenue in 10 years") and recorded a podcast on its business model. Neither was read in full. — [Naavik F2P](https://naavik.co/f2p-mobile/how-chess-com-100xd-mobile-revenue-in-10-years/); [Naavik podcast](https://naavik.co/podcast/queens-gambit-the-big-business-of-chess-com/)
- Puzzles take 30 seconds to 2 minutes, which fits short downtime windows and supports a daily habit. This is a Medium opinion piece, not data. — [Medium: Chess.com retention machine](https://medium.com/@ismailadebiyi/how-chess-com-turned-a-64-square-board-into-a-retention-machine-44e6104fa39e)
- GameAnalytics 2025 benchmarks:
  - Median D1 is about 22% and median D7 about 4%. Top-10% games reach about 40% D1 and 12% D7.
  - Median D30 is about 0.68–0.79%.
  - Baselines continued to decline during 2025, widening the gap between average and top games. — [GameDevReports: GameAnalytics 2025](https://gamedevreports.substack.com/p/gameanalytics-mobile-gaming-benchmarks); [GameAnalytics 2026 benchmarks](https://gamedevreports.substack.com/p/gameanalytics-mobile-and-pc-game); [InvestGame PDF](https://investgame.net/wp-content/uploads/2025/02/2025-GameAnalytics-Mobile-Gaming-Benchmarks.pdf)
- Puzzle genre benchmarks:
  - Puzzle games: about 31.85% D1, 12.18% D7 and 5.35% D30 (attributed to Mistplay; sample and year unverified).
  - Casual and puzzle games on Android: 28–32% D1, 9–12% D7 and 3.5–5% D30 (AppsFlyer 2022–23, older data).
  - The "40/20/10" rule of thumb is called outdated, with 35/15/5 proposed as more realistic. — [Segwise](https://segwise.ai/blog/mobile-gaming-app-user-retention-strategies.md); [GameGrowthAdvisor](https://gamegrowthadvisor.com/blog/2026-03-17-mobile-game-kpis-benchmarks-2026/); [InvestGame retention benchmarks 2026](https://investgame.net/wp-content/uploads/2026/01/2026-01-20-Mobile_retention_benchmarks_2026.pdf)
- Lichess's personalized "Recap" (Dec 2025) is a year-end re-engagement mechanic in the Spotify Wrapped style. — [Lichess blog](https://lichess.org/@/Lichess/blog/lichess-end-of-year-update-2025/YRiNKoaQ)

### Inferences
- Probable retention stack for a new chess game:
  1. A fast first win against a personality bot at the right level (D1).
  2. Daily puzzle or streak plus short timed puzzle modes (D7).
  3. Monthly or seasonal events with cosmetic unlocks, ratings and leagues, and social and correspondence play (D30).
- Monetization should meter depth (reviews, coach games, puzzle volume) rather than access to play, mirroring Chess.com's freemium model.
- Treat ~35/15/5 as a realistic target and ~40/12+ D1/D7 as top-decile.

### Gaps
- Found no Deconstructor of Fun or GameRefinery piece specific to chess.
- Chess.com has not publicly disclosed D1/D7/D30.
- No quantitative causal evidence was found for streaks or leagues in chess specifically. Duolingo-style streak evidence was not gathered in this pass.

## 3. AI coaching and human-like bots: state of the art 2025–2026 and user response

### Takeaway
State of the art pairs a human-like move model (Maia-2) with LLM- or voice-generated explanations on top of engine evaluation. Chess.com has productized this as Play Coach, Voice for Coach and celebrity coach personas. Maia-2's randomized Lichess test showed human-likeness gains without hurting engagement (rematch rate 41.2% vs 40.3%).

### Cited Findings
- Maia-2 (NeurIPS 2024):
  - It is a unified, skill-aware model and the most accurate human-move predictor, about 2 percentage points better than Maia-1.
  - It treats 27% of sampled positions monotonically across skill levels, versus 1% for Maia-1.
  - In a randomized Lichess experiment, rematch rates were 41.2% (Maia-2) versus 40.3% (Maia-1).
  - Limitations: no search, and it "cannot currently replace skilled human tutors". — [arXiv 2409.20553](https://arxiv.org/abs/2409.20553); [Microsoft Research](https://www.microsoft.com/en-us/research/?p=1091901)
- Chess.com coaching products: Play Coach teaches during the game, Voice for Coach gives real-time spoken evaluations, a Judit Polgar AI coach was added (May 2026), and star-voiced coaches launched around late 2025. — [MyChessPlan](https://mychessplan.com/chesscom-play-coach-review-2026-adult-improvers-coach-audit/); [Chess.com blog guide](https://www.chess.com/blog/TheChessPhilospher/latest-chess-com-update-guide); [Chess.com News](https://www.chess.com/news/view/choose-your-coach-on-chesscom)
- A crowded third-party "AI chess coach" market exists in 2026, including Noctie, Chess2EZ and multiple comparison roundups. The comparison sites are low-authority. — [Noctie](https://noctie.ai/); [Chess2EZ](https://joshsalway.com/articles/chess2ez-ai-chess-coach/); [AI Tools Bakery comparison](https://aitoolsbakery.com/blog/best-ai-chess-coach-apps/); [CheckmateX](https://checkmatex.app/blog/ai-chess-coach-apps-2026-are-they-worth-it)

### Inferences
- Human-like bots are now table stakes, and Maia-style models are open research. The differentiators are explanation quality, personality and voice, and training drawn from the user's own games. Chess.com has signalled all three on its roadmap, so the window is narrow.
- Rematch rate is a usable engagement KPI for bot quality.

### Gaps
- No rigorous public data on user satisfaction or retention lift from LLM chess explanations. Hallucinated analysis is a known risk, but no 2026 source quantifying it was retrieved.
- No Maia-3 or 2025–2026 follow-up was found in this pass.

## 4. Ratings, matchmaking, cold start with bots, fair play and anti-cheat

### Takeaway
Glicko-2 with a rating deviation is the de facto standard (Lichess) and suits a new game with sparse play. Undisclosed bots in human queues draw strong backlash and even litigation (AviaGames), so a cold-start bot fill must be clearly labeled. Chess.com closes about 105–136k accounts per month for fair play and mandates its "Proctor" tool in prize events.

### Cited Findings
- Lichess ratings and puzzles use Glicko-2, where the deviation expresses the system's confidence in a rating. — [Lichess FAQ](https://lichess.org/faq); [Lichess Q&A](https://lichess.org/qa/888/what-is-glicko-2-rating-volatility)
- Bot disclosure controversies:
  - AviaGames, a mobile skill-games company, faced a 2023 class action alleging "unbeatable" bots. The CEO denied it, a court cited internal communications suggesting bot use, and the parties later settled. — [NYU JIPEL](https://jipel.law.nyu.edu/angry-gamers-developer-caught-using-bots-in-disguise-of-humans/)
  - Marvel Rivals players found bot lobbies after loss streaks, NetEase did not confirm or deny, and the backlash was widespread. PC Gamer argues that sneaking bots into multiplayer matches makes a game "automatically trash". — [PC Gamer](https://www.pcgamer.com/games/fps/games-that-try-to-sneak-bots-into-multiplayer-matches-are-automatically-trash/); [Dexerto](https://dexerto.com/gaming/marvel-rivals-player-proves-devs-snuck-bots-into-quickplay-matches-3016959)
  - Bot backfill has also drawn scrutiny or backlash in Fortnite OG (leaked claim of up to 90 bots per match; Epic has not commented), PUBG console and Naraka. — [Insider Gaming](https://insider-gaming.com/fortnite-og-has-up-to-90-bots-per-game/); [DBLTap](https://dbltap.com/posts/pubg-console-bots-feedback-01e734n4gxz3); [PC Gamer: Naraka](https://www.pcgamer.com/au/naraka-bladepoint-bots/)
  - Chess.com users openly question whether bots appear as live players, so trust is sensitive here too. — [Chess.com forum](https://www.chess.com/forum/view/general/does-chess-com-use-bots-as-players-on-their-live-games)
- Chess.com fair-play closures in 2025 (titled-player closures in parentheses):

  | Month | Closures | Source |
  |---|---|---|
  | Jul | ~116k (20) | [Jul](https://www.chess.com/blog/FairPlay/fair-play-update-july-2025) |
  | Aug | ~123k (16) | [Aug](https://www.chess.com/blog/FairPlay/fair-play-update-august-2025) |
  | Sep | ~125k (24) | [Sep](https://www.chess.com/blog/FairPlay/fair-play-update-september-2025) |
  | Oct | ~105k (18) | [Oct](https://www.chess.com/blog/FairPlay/fair-play-update-october-2025) |
  | Nov | ~126k (16) | [Nov](https://www.chess.com/blog/FairPlay/fair-play-update-november-2025) |
  | Dec | ~136k (11) | [Fair Play blog index](https://www.chess.com/blog/FairPlay); Dec update published 26 Jan 2026 |

  Background on volumes: [Breaking down 100,000 closures a month](https://www.chess.com/blog/FairPlay/breaking-down-100-000-closures-a-month)
- Chess.com's "Proctor" tool:
  - It launched broadly in early Sep 2025 and is mandatory for Titled Tuesday. As of Sep 2025, all players in prize events use Proctor.
  - Chess.com credits it with shifting titled-player cheating from prize events to pool play.
  - Detection is now focused on cheating early in an account's history. — [Chess.com Fair Play](https://www.chess.com/fair-play); [Fair Play Update Aug 2025](https://www.chess.com/blog/FairPlay/fair-play-update-august-2025)

### Inferences
- Use Glicko-2 (or Glicko-2 for puzzles too). High initial deviation lets new players converge quickly, which helps a small player base.
- For cold start, fill queues with **labeled** personality bots ("Play a bot now while we find a human") and never present bots as human-rated opponents. This avoids AviaGames-type legal and trust risk.
- Anti-cheat should be planned from day one at roughly 1% monthly-closure scale. Engine-assisted cheating at Chess.com runs above 100k accounts per month, with a focus on new accounts. Prize or competitive modes need stronger proctoring.

### Gaps
- No public detail on Chess.com's matchmaking algorithm or its use of bots in queues.
- No official 2026 fair-play monthly numbers were retrieved.
- No US or EU regulatory guidance specific to bot disclosure was found.

## 5. Kids/family, schools and accessibility

### Takeaway
ChessKid is the incumbent for the kids and school segment. It spreads through district and nonprofit programs: whole districts run on it, and nonprofits bundle Gold memberships into classes. It added enterprise teacher, school and district features in 2026. Lichess offers a blind-mode accessibility path.

### Cited Findings
- Orange County Public Schools (Florida):
  - About 200 schools are active on ChessKid.
  - A districtwide competition ran from Sep 2025 to Feb 2026, with 56 schools in qualifiers and 31 in finals.
  - Totals: 95,888 student logins and 144,443 games. — [ChessKid case study](https://www.chesskid.com/learn/articles/how-one-florida-district-turned-chess-into-144,000-game-movement)
- ChessKid's spring 2026 update added enterprise features for teachers, schools and districts. A mid-year 2026 update also exists. — [ChessKid Spring 2026](https://www.chess.com/blog/ChessKid/whats-new-on-chesskid-for-spring-2026); [ChessKid mid-year 2026](https://www.chesskid.com/learn/articles/chess-2026-mid-year-updates)
- Chess in the Schools (NYC) gives participants a free 1-year ChessKid Gold membership and teaches about 6,000 students in 2025–26. — [Chess in the Schools](https://chessintheschools.org/programs/)
- Bay Area Chess bundles a ChessKid membership ($49 annual value) into class fees. Charlotte Chess Center gives Gold memberships to all enrolled students. — [Bay Area Chess](https://enrichment.bayareachess.com/2026); [Charlotte Chess Center](https://www.charlottechesscenter.org/schools)
- ChessKid partners with the European Chess Union for school teachers (Dec 2025). — [ECU Edu](https://edu.europechess.org/2025/12/06/collaboration-with-chesskid-to-support-ecu-school-chess-teachers-and-their-students/)
- FIDE has published a global survey of chess in schools across 100 countries. Not read. — [FIDE](https://www.fide.com/?p=50813)
- Lichess provides a blind mode for screen-reader users. — [Lichess blog index (Accessibility – Enable blind mode)](https://lichess.org/blog?page=2)

### Inferences
- The school channel is B2B2C. Teacher dashboards, district competitions and class bundles drive kid acquisition, while COPPA-safe, no-chat or curated social features are required.
- Roblox overlaps with the under-13 audience, so a kid-safe ChessMaster on Roblox may reach kids that ChessKid reaches through schools.

### Gaps
- No official ChessKid member or school totals for 2026.
- No data on accessibility usage or retention.
- No evidence was gathered on Chess.com's own accessibility features.

## 6. Roblox chess: top experiences, visits/CCU, monetization, audience wants

### Takeaway
Roblox chess is a niche. The leading experience, CHESS!, has about 115M lifetime visits and a peak of about 3K CCU, small next to Roblox hits. Third-party trackers disagree on the figures. Chess-specific monetization data was not found. Roblox norms favor cosmetic game passes, and a May 2026 platform change ended cross-game sales of passes and products.

### Cited Findings
- Top chess experiences per third-party trackers (figures conflict between trackers):

  | Experience | Developer | Visits | CCU | Notes | Source |
  |---|---|---|---|---|---|
  | CHESS! | Cookie development | ~115.3M | ~3K peak | Launched Jan 2021 | [RoWatcher](https://rowatcher.com/games/2283649692/chess) |
  | Chess Club | Aureus Chess Club | ~22M | ~4.6K peak | | [RoTrends](https://rotrends.com/game/7266261686/Chess-Club) |
  | RoChess! | 1 Elo Chess | ~17.4M (RoTrends) or 18.5M (RoLearn) | | Conflicting figures | [RoTrends](https://www.rotrends.com/game/10768845402/RoChess); [RoLearn](https://rolearn.dev/games/10768845402/) |
  | Chess Practice! | | ~2.0M | | | [RoWatcher](https://rowatcher.com/games/9953683569/chess-practice) |

  Variants such as "Chess with guns" and "Chess Islands" also exist. — [RoWatcher Chess with guns](https://rowatcher.com/games/6161565331/chess-with-guns); [Roblox: Chess Islands](https://www.roblox.com/games/79220012093766/Chess-Islands)
- Roblox monetization norms:
  - Game Passes (permanent purchases for VIP perks and cosmetics) are the main tool.
  - Roblox takes about 30% and the creator receives 70% as Earned Robux eligible for DevEx.
  - Guides advise against selling PvP advantages.
  - On 29 May 2026, Roblox disabled cross-game sales of Game Passes and Developer Products.
  - Sources are developer guides, not official Roblox docs. — [UGCCraft pricing guide](https://www.ugccraft.com/blog/roblox-game-passes-pricing-guide/); [RobloxBay](https://robloxbay.com/blog/roblox-game-monetization-guide); [Creation.dev](https://www.creation.dev/blog/monetize-your-roblox-game)

### Inferences
- The peak CCU of about 3–5K suggests the Roblox audience for "pure" chess is small. Hybrid or variant formats (chess with guns, islands or social hubs) and social hangouts may matter more than fidelity.
- Monetize with cosmetics: piece and board skins, capture effects, emotes, VIP rooms. Keep gameplay fair.
- Quick matches and party or friend play suit Roblox's social sessions.

### Gaps
- No verified current CCU or revenue for Roblox chess experiences.
- No developer interviews.
- No Roblox-official data on what chess players want.
- RoMonitor and Rolimon's were not accessed.

## 7. Differentiation opportunities for a new entrant in 2026

### Takeaway
The incumbents are strong on scale, coaching and anti-cheat, which leaves several gaps a new entrant could fill:
1. **Transparent, personality-rich human-like bots** that fill cold-start queues honestly.
2. **AI coaching from the user's own games** that is free or cheap. Chess.com meters this heavily: 1 review per day and 1 coach game per month free.
3. **Cross-platform social play on Roblox plus mobile**, with kid-safe design.
4. **Live-ops cosmetics and seasonal content** tuned for casual and younger players.

### Cited Findings
- Chess.com free-tier limits leave room for a generous competitor: 1 Game Review per day and 1 Play Coach game per month. — [MyChessPlan](https://mychessplan.com/chesscom-play-coach-review-2026-adult-improvers-coach-audit/)
- Chess.com's own roadmap targets coaching summaries, training from the user's own games and more human-like bots, so differentiation here is time-limited. — [Naavik](https://naavik.co/digest/chess-the-everything-store/)
- Maia-2 is published research usable as a reference for human-like play. — [arXiv 2409.20553](https://arxiv.org/abs/2409.20553)
- Covert bot backfill carries legal and reputational risk. — [NYU JIPEL](https://jipel.law.nyu.edu/angry-gamers-developer-caught-using-bots-in-disguise-of-humans/); [PC Gamer](https://www.pcgamer.com/games/fps/games-that-try-to-sneak-bots-into-multiplayer-matches-are-automatically-trash/)
- Roblox chess leaders are small (CCU of about 3–5K), suggesting no dominant, high-quality chess experience exists on Roblox. — [RoWatcher](https://rowatcher.com/games/2283649692/chess); [RoTrends](https://rotrends.com/game/7266261686/Chess-Club)
- Play Magnus is reportedly in maintenance mode, and Chess Royale reviews note a decline. Both leave gaps in casual, "gamified" chess apps. — [Chessiverse](https://chessiverse.com/compare/chessiverse-vs-play-magnus); [Chess Royale App Store](https://apps.apple.com/us/app/id1434658250?l=en-us)

### Inferences
- Do not try to out-feature Chess.com head-on. Focus on:
  - a distinct game feel and characters (story-driven personality bots, chess-RPG progression)
  - honest bot labeling
  - a fun-first, kid-safe Roblox presence that funnels into mobile
- Anti-cheat and fair-play investment is non-negotiable if rated or competitive modes exist.

### Gaps
- No market-sizing data for chess-variant or casual chess segments.
- No survey data on unmet user needs.
- Sensor Tower and AppMagic competitor revenue rankings were not retrieved.
