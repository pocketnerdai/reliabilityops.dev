# ChessMaster: Open-Source Building Blocks, Licenses and Technical Architecture

Research date: December 2026. This is not legal advice: every licensing conclusion below should be confirmed by a lawyer who knows software licensing before you ship a paid app. Research limits: `lichess.org` and `devforum.roblox.com` could not be fetched from this session because the network blocked them, and the GitHub API was not enabled. Where a claim relied on those sites, it comes from search-result snippets, not the full page. Package licenses were checked directly against the npm registry (`registry.npmjs.org/<pkg>/latest`) on 2026-12-06.

## 1. Chess engines: can a closed-source paid app bundle Stockfish, and what are the alternatives?

### Takeaway
Stockfish is GPLv3, so if you bundle it the app has to satisfy the GPL: either the whole combined app is GPL and its source is published, or the engine is kept as a separate program. The App Store's position on the GPL has never been settled. There is a precedent for removal (VLC and GNU Go, 2010–11) and a precedent for tolerance (Stockfish's own authors ship it on Apple's store). The cleanest commercial options are: (a) run Stockfish server-side, (b) ship the engine as a separate, unmodified GPL executable or module, with its source offered and a clear "aggregate" boundary (lawyer to confirm), or (c) use a permissively licensed engine or model such as Maia-2 (MIT).

### Cited Findings
- The Stockfish team's own App Store listing says "Stockfish is completely free, and the source code is available on our website (stockfishchess.org) under the GPLv3 license." The engine's authors distribute it through Apple. — [Apple App Store listing: Stockfish Chess](https://apps.apple.com/kr/app/stockfish-chess/id801463932?mt=12)
- Talkchess forum users argue that Apple's distribution terms add restrictions beyond the GPL, citing the FSF's position. One poster says Stockfish stays on the store only because its developers don't object, and another says commercial Stockfish clones may breach the GPL by hiding the engine's origin or omitting the license text. These are forum opinions, not rulings. — [talkchess thread](https://talkchess.com/viewtopic.php?p=408934); [talkchess](https://talkchess.com/viewtopic.php?p=887141)
- The Stockfish developers have enforced the GPL before. In their lawsuit against ChessBase, they said leading Stockfish developers had "terminated their GPL license with ChessBase permanently." That shows the copyright holders do enforce. — [talkchess: Stockfish lawsuit against ChessBase](https://talkchess.com/viewtopic.php?p=900059)
- VLC precedent: Apple pulled VLC for iOS from the App Store on 7 January 2011 after VLC developer Rémi Denis-Courmont complained that the store's terms conflicted with GPLv2. He cited GNU Go, which had been removed from the App Store in 2010 under similar circumstances. — [9to5Mac](https://9to5mac.com/2011/01/07/vlc-for-ios-removed-from-the-app-store/); [Engadget/TUAW, "The GPL, the App Store, and you"](https://www.engadget.com/2011-01-09-the-gpl-the-app-store-and-you.html); [OSnews](https://www.osnews.com/story/24225/no-gpl-apps-for-apples-app-store/)
- The FSF's counsel reportedly saw the App Store's usage restrictions as a GPL breach whatever the price. An FSF compliance engineer wrote that "there's certainly nothing in the GPL that would require [Apple] to do that," meaning removal is Apple's own choice. — [vlc-devel: FSF position on GPLv2 & App Store terms (Nov 2010)](https://mailman.videolan.org/pipermail/vlc-devel/2010-November/077044.html); [TUAW/Engadget](https://www.engadget.com/2011-01-09-the-gpl-the-app-store-and-you.html). (This information is from 2010–2011.)
- Apple's Developer Program License Agreement §3.3.22, as quoted on Apple's developer forums, says: "If Your Application includes any FOSS, You agree to comply with all applicable FOSS licensing terms." A forum reply (not an Apple statement) says GPL code is "mostly OK" in App Store apps, provided the end-user terms do not conflict with the GPL. — [Apple Developer Forums: App Store & GPL-2.0](https://developer.apple.com/forums/thread/722101); [Apple DPLA](https://developer.apple.com/support/terms/apple-developer-program-license-agreement)
- Apple's Schedule 2/3 lists "Your End-User license agreement ('EULA'), if any" as an item a developer can submit. A custom EULA is the usual way to keep Apple's standard EULA from conflicting with the GPL. — [Apple Schedule 2 and 3 (2025-10-08)](https://developer.apple.com/support/downloads/terms/schedules/Schedule-2-and-3-20251008-English.pdf)
- The Lichess mobile app is GPL-3.0, written in Flutter/Dart. Its README describes a release process to Google Play and F-Droid. The README fetched did not describe how Stockfish is embedded or mention the iOS App Store. — [lichess-org/mobile on GitHub](https://github.com/lichess-org/mobile)
- Stockfish WASM, Lichess build: the GitHub repo `lichess-org/lila-stockfish-web` lists GPL-3.0. It ships Stockfish 19, a size-optimised "sf_19_smallnet" NNUE build, sf_dev (dev-20261121), and Fairy-Stockfish 14, plus legacy builds (stockfish.js = SF10 without shared memory). The README says it is "optimized for the lichess.org website" and "not straight-forward to load and use". The build uses a pthread pool (`-sPTHREAD_POOL_SIZE=8`). — [GitHub lichess-org/lila-stockfish-web](https://github.com/lichess-org/lila-stockfish-web)
- License conflict to flag: the npm package `@lichess-org/stockfish-web` v0.6.1 declares **AGPL-3.0-or-later**, while the GitHub repo shows GPL-3.0. — [npm registry: @lichess-org/stockfish-web](https://registry.npmjs.org/@lichess-org/stockfish-web/latest); [GitHub](https://github.com/lichess-org/lila-stockfish-web)
- `stockfish` on npm (nmrugg/stockfish.js) is at v19.0.1, licensed GPL-3.0. — [npm registry: stockfish](https://registry.npmjs.org/stockfish/latest)
- Maia, the original human-like bot from CSSLab: its repo states the software is GPL-licensed. Its models are lc0 weights (`.pb.gz`), and the README describes them as "just brains (weights) and require a body to work," meaning they need lc0. — [GitHub CSSLab/maia-chess](https://github.com/CSSLab/maia-chess)
- Maia-2 README: "released under the MIT License". It recommends Maia-3 for new projects. — [GitHub CSSLab/maia2](https://github.com/CSSLab/maia2)
- A derived model on Hugging Face (UniMaia) says its artifacts are GPL-3.0 because they derive from "an Lc0 GPL-3.0 model". This means lc0 networks and code carry GPL-3.0 obligations. — [Hugging Face shermansiu/unimaia](https://huggingface.co/shermansiu/unimaia)
- Open-source Maia apps on F-Droid are copyleft. Mobile Maia (AGPL-3.0-only) runs Maia-3 from the University of Toronto CSSLab. MoveAPiece (GPL-3.0-or-later) bundles Maia's neural network on-device. This shows on-device Maia is feasible on mobile. — [F-Droid: Mobile Maia](https://f-droid.org/packages/com.dash1971.maia_chess/); [IzzyOnDroid: MoveAPiece](https://apt.izzysoft.de/fdroid/index/apk/de.schliweb.moveapiece?repo=main)
- A Lichess blog post titled "Introducing Maia-3: free and open source" exists. It could not be fetched (lichess.org was blocked), so the Maia-3 license is unconfirmed. — [Lichess blog (search result)](https://lichess.org/@/ashtonanderson/blog/introducing-maia-3-free-and-open-source/vCPPRtX3)

### Inferences
- **Lowest-risk path for a closed, paid app:** run Stockfish (and lc0/Maia if used) **server-side** behind an API. Plain GPLv3 (unlike AGPL) is triggered by distribution, not by network use, so serving moves from a server does not oblige you to release your app's source. Do not use the AGPL-labelled `@lichess-org/stockfish-web` package server-side, because AGPL §13 covers network use. The trade-off is that offline play needs a fallback engine.
- **Offline play:** bundle a permissive engine (see Gaps: candidates need license checks), or use Maia-2 (MIT) weights with your own small inference runtime. Another option is to ship Stockfish as a clearly separate GPL component: unmodified, with its license, source offer and attribution, talking over UCI in a separate worker or process. Many developers treat a separate program talking over UCI as "mere aggregation", but a WASM module or static library linked into an iOS binary is much weaker ground. A lawyer must confirm this.
- **Ship a custom EULA on iOS** that does not add restrictions over GPL components. Stockfish's own authors ship on the App Store, and the GNU Go/VLC removals came from a copyright holder complaining, so the practical risk depends on the copyright holders. The Stockfish team enforces against closed commercial misuse (ChessBase).
- **Maia-2 (MIT) is the standout permissive option for human-like bots.** Original Maia-1 and lc0 are GPL.

### Gaps
- Permissively licensed strong engines (for example, candidates such as Ethereal, Arasan or others) could not be license-verified, because the GitHub API was unavailable. Verify each candidate's LICENSE file before adopting it.
- Maia-3's license and Maia-2 weights' license (beyond the README's statement) are unconfirmed.
- No court ruling or official Apple/FSF statement on GPLv3 (as opposed to GPLv2) and the App Store was found. It is also unconfirmed whether the Lichess iOS app ships Stockfish on-device; the fetched README did not say.

## 2. Rules and UI libraries: what can and can't be reused in a commercial closed app

### Takeaway
Use **chess.js (BSD-2-Clause)** for rules and **react-chessboard or cm-chessboard (MIT)**, or a custom renderer, for the board. Avoid **chessground, chessops (both GPL-3.0-or-later) and Lichess code (lila, the AGPL server; mobile, GPL)** in a closed app. They are good references for UX ideas only, not for copying code.

### Cited Findings
- `chess.js` v1.4.0: license **BSD-2-Clause**. — [npm registry: chess.js](https://registry.npmjs.org/chess.js/latest)
- `chessground` v9.2.1 (lichess-org): license **GPL-3.0-or-later**. — [npm registry: chessground](https://registry.npmjs.org/chessground/latest); [npm](https://www.npmjs.com/package/chessground)
- `chessops` v0.15.2 (niklasf): **GPL-3.0-or-later**. — [npm registry: chessops](https://registry.npmjs.org/chessops/latest)
- `react-chessboard` v5.12.4: **MIT**. — [npm registry: react-chessboard](https://registry.npmjs.org/react-chessboard/latest); [GitHub Clariity/react-chessboard](https://github.com/Clariity/react-chessboard)
- `cm-chessboard` v8.15.8 (shaack): code **MIT**. One piece set it bundles (Staunty SVG pieces) is **CC BY-NC-SA 4.0**, which forbids commercial use, so use the default pieces or your own art. — [npm registry: cm-chessboard](https://registry.npmjs.org/cm-chessboard/latest); [cm-chessboard README (fork)](https://github.com/noeRls/cm-chessboard)
- `@chrisoakman/chessboardjs` v1.0.0: **MIT**. It is older, jQuery-based and last released at 1.0.0. — [npm registry](https://registry.npmjs.org/@chrisoakman/chessboardjs/latest)
- The React wrapper `react-chess/chessground` is also GPL-3.0. — [GitHub react-chess/chessground](https://github.com/react-chess/chessground)
- The Lichess mobile app is GPL-3.0 (Flutter). — [GitHub lichess-org/mobile](https://github.com/lichess-org/mobile)

### Inferences
- GPL/AGPL Lichess code (lila, chessground, chessops, the mobile app) cannot be incorporated into a closed-source app. Studying its architecture and UX (premove, drag behaviour, animation) and reimplementing independently is normal practice. Copying code, or close translations of it, is not.
- For a premium feel, the board is your product's signature. Plan a custom renderer (Canvas/WebGL/Skia, or 3D), with chess.js as the rules layer and your own piece art. Piece-set licenses are a common trap, as the cm-chessboard example shows.

### Gaps
- The lila (lichess server) license was not fetched in this session. It is widely known to be AGPL-3.0, but confirm it on the repo.

## 3. Puzzle and opening data licenses

### Takeaway
The Lichess open database (games and puzzles) is described as **CC0 / public domain**. The puzzle CSV holds about 6.06M rated, tagged puzzles and was updated 2026-07-29. That makes it usable in a commercial app (attribution is courteous, not required), but confirm on database.lichess.org.

### Cited Findings
- database.lichess.org lists `lichess_db_puzzle.csv.zst` with **6,057,356** puzzles, "rated, and tagged," last updated **2026-07-29**. Older guides refer to `.csv.bz2`. — [database.lichess.org](https://database.lichess.org/)
- Lichess training pages (search snippet) say puzzles "are in the public domain, and can be downloaded from database.lichess.org." — [Lichess: Puzzles by openings](https://lichess.org/training/openings)
- Third parties state that the Lichess data is CC0. The F-Droid "Chess Puzzles" app cites CC0 1.0 for its Lichess puzzles, and sodascience/lichess_db states "the lichess data is licensed under the Creative Commons CC0 license." — [F-Droid Chess Puzzles](https://f-droid.org/packages/dk.cocode.chess/); [ecosyste.ms sodascience/lichess_db](https://awesome.ecosyste.ms/projects/github.com%2Fsodascience%2Flichess_db)
- Example ingestion workflow: wget the `.zst` file, then decompress with zstd to CSV. — [mgmarlow blog, Feb 2025](https://mgmarlow.pages.dev/words/2025-02-03-pulling-puzzles-from-lichess)
- The database repository is on GitHub. — [github.com/lichess-org/database](https://github.com/lichess-org/database)

### Inferences
- Puzzle ratings and themes come pre-tagged, so a puzzle mode, puzzle rush and themed training can ship on day one from the CSV. Re-rate the puzzles against your own player pool over time.
- For opening names and ECO codes, the `lichess-org/chess-openings` dataset is the usual source. Its license could not be verified here.

### Gaps
- No first-party CC0 statement from Lichess's own license page was retrieved (lichess.org was blocked). Confirm the wording on database.lichess.org.
- Opening-book (Polyglot `.bin`) licenses were not researched. Many books circulate with unclear provenance, so prefer building your own book from CC0 game data.

## 4. Cross-platform options for iOS, Android and web (2025–2026)

### Takeaway
For a 2D-first premium chess game, a **web-tech codebase (TypeScript, with Canvas/WebGL or a React-based UI) wrapped with Capacitor**, or **Flutter**, are the strongest single-codebase options for iOS, Android and web. Lichess itself chose Flutter. **Godot 4.6** is a credible free (MIT) option if you want 3D boards. **Unity** is viable again after cancelling the Runtime Fee, but carries seat costs above a $200K revenue cap.

### Cited Findings
- Unity cancelled the Runtime Fee for games in September 2024 and returned to seat-based subscriptions. — [Unity blog: Unity is canceling the Runtime Fee](https://unity.com/blog/unity-is-canceling-the-runtime-fee)
- From 1 January 2025: Pro rose 8%, Enterprise 25%, and the Unity Personal revenue/funding cap doubled from $100K to $200K (with Unity 6). — [Unity: plan pricing and packaging updates](https://unity.com/blog/news/plan-pricing-and-packaging-updates)
- 2026: Unity Pro and Enterprise rose a further 5% from 12 January 2026. Pro is required above $200K in revenue or funding, and Enterprise above $25M. Havok Physics was dropped from the Pro, Enterprise and Industry plans on 6.0 LTS. — [Unity runtime-fee / pricing page](https://unity.com/runtime-fee); [Unity terms update](https://unity.com/blog/terms-update-runtime-fee-cancellation)
- Godot 4.6 shipped. Maintenance release 4.6.3 is dated 20 May 2026, and 4.7 is in beta. 4.6 added Android instrumented tests, Android device mirroring in the editor, GABE (Gradle builds from the Android/XR editor) and iOS UIScene lifecycle events. 4.6.3 fixed iOS one-click deploy with Xcode 26. — [Godot 4.6.3 release](https://godotengine.org/article/maintenance-release-godot-4-6-3/); [Godot mobile update Apr 2026](https://godotengine.org/article/godot-mobile-update-apr-2026/); [Godot 4.6 release page](https://godotengine.org/releases/4.6/)
- The Lichess mobile app (a large chess app, open source) is built with Flutter/Dart. — [GitHub lichess-org/mobile](https://github.com/lichess-org/mobile)

### Inferences
- **Recommended, Option A: TypeScript with Capacitor.** It maximises code reuse with the web build, uses chess.js and a WASM engine natively in the browser, and can share TypeScript types with a TS backend (Nakama's TS runtime, Colyseus or Workers). The risks are webview performance for heavy 3D and the "feels like a web app" problem, which you mitigate with native haptics and sound and a custom renderer.
- **Option B: Flutter.** Lichess's proven path gives a more native feel. Flutter web is weaker for SEO and first load, and the rules layer would be Dart (you would need a permissive Dart chess library, not Lichess's GPL code).
- **Option C: Godot 4.6 (MIT, no fees).** Best if a 3D board or animated pieces are the differentiator, with Android/iOS/web exports. Web export features got little coverage in 2026 notes. Unity is fine commercially again but adds seat costs and has a trust history.
- React Native is viable, but its web target and canvas-heavy rendering add friction relative to Capacitor for a board game. This comparison is based on general knowledge; no source was retrieved.

### Gaps
- No 2025–2026 sources were retrieved on Capacitor, React Native or Flutter performance for games, on Godot web export (WASM threads/size), or on a current Unity Pro seat price. One search noted an ambiguous $2,310/yr figure, which is unconfirmed.

## 5. Roblox: existing chess experiences, tooling, and whether an engine can run in Luau

### Takeaway
A competent chess engine **can run in pure Luau**. A 2025–26 DevForum project reports bitboards, alpha-beta enhancements and Parallel Luau, with depth-5 searches in about 0.5 s. That makes an in-Roblox engine the default for the bot, with HttpService to your backend for ratings, accounts and optional heavy analysis. HttpService is capped at **500 requests/min per game server**. The Roblox chess niche exists and is mid-sized: the top "CHESS!" experience has about 115M visits and a 3K peak CCU in April 2026.

### Cited Findings
- DevForum "Roblox Chess Game with extremely fast bot in 100% Luau": magic bitboards, iterative deepening, quiescence, null-move and futility pruning, aspiration windows and Parallel Luau. In-game timings: depth 3 at 6 ms, depth 4 at 44 ms, depth 5 at 544 ms. The author represents 64-bit integers as lo/hi halves. This comes from a search snippet; the page could not be fetched. — [DevForum thread 4096700](https://devforum.roblox.com/t/roblox-chess-game-with-extremely-fast-bot-in-100-luau-can-see-up-to-15-moves-ahead/4096700)
- An older DevForum post claims a Lua chess engine generating 500,000 moves/sec. — [DevForum: Chess Engine generates 500000 moves per second](https://devforum.roblox.com/t/chess-engine-generates-500000-moves-per-second/1857980)
- DevForum advice gives two routes: run the engine on an external server via HttpService, or reimplement it in Lua. — [DevForum: How to make a "computer player"](https://devforum.roblox.com/t/how-to-make-an-computer-player/845954)
- `@rbxts/minimax` is a generic minimax library for roblox-ts (TypeScript to Luau). — [npm @rbxts/minimax](https://www.npmjs.com/package/%40rbxts%2Fminimax)
- Roblox docs: in-game HTTP requests count toward "the fixed limit of 500 HTTP requests per minute per Roblox game server". Open Cloud endpoints have separate per-key limits. — [Roblox Creator Docs: In-game HTTP requests](https://create.roblox.com/docs/en-us/cloud-services/http-service); [Roblox Creator Docs: Rate limits](https://create.roblox.com/docs/cloud/reference/rate-limits)
- DevForum (anecdotal): exceeding the limit can stall requests for about 30 s. One thread reports much lower effective limits in live single-player servers than in Studio. This is unconfirmed. — [DevForum: HttpService limits don't line up](https://devforum.roblox.com/t/httpservice-limits-dont-line-up-with-my-metrics-of-how-often-im-getting-them/2707917); [DevForum 2449201](https://devforum.roblox.com/t/2449201)
- Existing experiences (third-party trackers, snapshots):
  - "CHESS!" has about 115.3M visits and peaked at 3K CCU in April 2026. — [RoWatcher](https://rowatcher.com/games/2283649692/chess); [Rotrends](https://rotrends.com/game/2283649692/CHESS)
  - "Chess Club" has about 17.8M visits and 41K favourites. — [Bloxodes](https://bloxodes.com/lists/top-trending-roblox-board-card-games)
  - "RoChess!" has about 2K online. — [RoWatcher](https://rowatcher.com/games/10768845402/rochess)
  - "Chess Practice!" has about 2.0M visits. — [RoWatcher](https://rowatcher.com/games/9953683569/chess-practice)
- By comparison, Brookhaven RP had more than 78B visits as of January 2026. — [Statista](https://www.statista.com/statistics/1220905/roblox-most-visited-games)

### Inferences
- **Architecture:** a separate Luau codebase (or roblox-ts, so it can share TypeScript types and logic with the main app; roblox-ts compiles TS to Luau). Run the rules and a modest bot server-side in Luau, so clients cannot cheat. Use HttpService only for low-frequency calls: login linking, rating sync, cosmetics entitlements and optional "deep analysis" from your Stockfish server. One game uses only a few requests, so the 500/min cap only matters for chatty designs.
- Do not hand-port GPL engines (Stockfish, Sunfish variants and others) into Luau unless you accept GPL for that code. Write the Luau engine from scratch or port a permissive one.
- On Roblox, chess competes on social and 3D spectacle (avatars, wagers in cosmetics, tournaments), not engine strength. The top titles reach low-thousands CCU.

### Gaps
- Rojo and Wally (the standard external tooling for file-based Luau development and package management) could not be verified via sources in this session. Their licenses and status are unconfirmed here.
- Roblox script execution-time limits, Parallel Luau constraints and memory limits for engines were not sourced. Neither were monetisation rules (Robux, DevEx) or policies on linking Roblox accounts to external accounts. These need a check of Roblox's ToS and Creator Docs, as off-platform linking is restricted.

## 6. Shared backend: accounts, ratings, matchmaking, realtime and anti-cheat

### Takeaway
**Nakama (Apache-2.0 client; open-source server)** provides accounts, matchmaking, leaderboards, chat and server-authoritative matches out of the box, which makes it the best fit for a multi-game framework. **Colyseus (MIT)** is a lighter TypeScript room server. **Cloudflare Durable Objects** fit a "one DO per game" model well, since chess is low-bandwidth, and the site already runs on Cloudflare. Hibernation makes idle games nearly free.

### Cited Findings
- Nakama features: user accounts, social login, matchmaking, realtime multiplayer, chat, groups/clans, and dynamic or seasonal leaderboards. 2.0 added a new matchmaker and server-authoritative multiplayer. — [Nakama README](https://raw.githubusercontent.com/heroiclabs/nakama/HEAD/README.md); [Heroic Labs: Nakama](https://heroiclabs.com/nakama/)
- Nakama licensing:
  - A sponsored Game Developer article says Nakama is Apache 2.0. — [Game Developer](https://www.gamedeveloper.com/game-platforms/embracing-the-future-of-open-source-game-servers-with-nakama)
  - The JS client `@heroiclabs/nakama-js` v2.8.0 is Apache-2.0. — [npm registry](https://registry.npmjs.org/@heroiclabs/nakama-js/latest)
  - Heroic's own site says "Licenses will vary". — [Heroic Labs](https://heroiclabs.com/nakama/)
- Whether open-source Nakama clusters across nodes is disputed. A Heroic employee says clustering is not part of the OSS build, while a critic says OSS is "single server only". — [Unity Discussions thread](https://discussions.unity.com/t/nakama-an-open-source-distributed-server-for-realtime-games/657543)
- `colyseus` v0.18.12: **MIT**. — [npm registry: colyseus](https://registry.npmjs.org/colyseus/latest)
- Cloudflare Durable Objects pricing:
  - Requests: 1M included, then $0.15 per million. Incoming WebSocket messages are billed at 20:1, and outgoing messages are free.
  - Duration: 400,000 GB-s included, then $12.50 per million GB-s.
  - Hibernation: no duration charges accrue while clients stay connected to a hibernated DO.
  - Free tier: 100K requests/day.
  
  — [Cloudflare DO pricing](https://developers.cloudflare.com/durable-objects/platform/pricing); [DO WebSockets best practices](https://developers.cloudflare.com/durable-objects/best-practices/websockets/)
- Liveblocks (a production case) credits hibernation with reducing costs. — [Cloudflare Liveblocks case study](https://www.cloudflare.com/it-it/case-studies/liveblocks/)

### Inferences
- **Recommended:** keep the backend server-authoritative. The server holds the board (chess.js runs on Node, Workers or Nakama's TS runtime) and validates every move, then applies Glicko-2 ratings server-side. Either use Nakama self-hosted on Postgres as the multi-game platform (its features map almost one-to-one onto the "shared kit"), or a Cloudflare-native stack: Workers for the API, a Durable Object per game or matchmaking queue, D1 or Postgres for accounts and ratings, with a Stockfish analysis service on a container or VM, since Workers cannot run native Stockfish.
- **Anti-cheat basics for chess:**
  - Server-side move validation and clocks (never trust client time).
  - Ban engine use in rated games via statistical detection: compare player moves to engine top choices and accuracy relative to rating, plus timing patterns. Run it asynchronously post-game using your server Stockfish.
  - Report and review queues.
  - Separate casual and rated pools, with provisional ratings for new accounts.
  - On mobile, add device attestation (App Attest / Play Integrity) for rated play.
  
  These are general practices; no 2025–26 source was retrieved for them.

### Gaps
- Supabase (auth, Postgres, realtime) was not researched with sources. Neither was an authoritative statement of the Nakama server's LICENSE file (GitHub was unavailable), or published anti-cheat methodologies (for example, Lichess's "Irwin"/"Kaladin" systems).

## 7. Reusable game framework: what goes in the shared kit

### Takeaway
Structure the codebase as a monorepo with a **platform-agnostic "core" kit**, **per-game rule and content packages**, and **thin platform shells** (Capacitor/Flutter app, web, Roblox). The kit owns identity, entitlements, economy, leaderboards, analytics and live ops. Each game supplies only its rules engine, bot and renderer.

### Cited Findings
- Nakama already bundles most kit primitives (accounts, social login, leaderboards incl. seasonal, groups, chat, matchmaking, authoritative matches) for multiple engines including Godot and Unity. That makes it a natural backend for a multi-game studio kit. — [Heroic Labs: Nakama](https://heroiclabs.com/nakama/); [Nakama README](https://raw.githubusercontent.com/heroiclabs/nakama/HEAD/README.md)
- The Lichess mobile app shows the release-pipeline pattern for an open-source chess client shipping to Google Play and F-Droid from one Flutter repo. — [GitHub lichess-org/mobile](https://github.com/lichess-org/mobile)

### Inferences
- **Suggested monorepo layout** (design proposal, not sourced):
  - `packages/kit-core`: auth (Sign in with Apple, Google, guest, and Roblox account linking where allowed), profile, entitlements and purchase receipt validation (App Store Server API, Play Billing, Stripe for web), wallet/economy, leaderboards, seasons, A/B and remote config, analytics event schema, push and notifications, moderation and reporting, feature flags, crash reporting.
  - `packages/kit-ui`: design tokens, shell screens (store, settings, profile, leaderboard, onboarding), and audio and haptics services.
  - `packages/game-chess`: rules (chess.js), bot interface (`Engine` adapters: local-permissive, server-Stockfish, Maia), puzzles importer, rating policy.
  - `apps/mobile-web` (Capacitor or Flutter), `apps/roblox` (Luau or roblox-ts, which reuses kit types via codegen), `services/backend` (Nakama modules or Workers/DOs), `services/analysis` (Stockfish/lc0 in containers, GPL components isolated here).
  - A **license-boundary rule:** GPL/AGPL code may live only in `services/analysis`, never in shipped client packages. Enforce it in CI with a license scanner.
- A second game (checkers, Go, reversi) then reuses everything except the `game-*` package, the renderer and the bot.

### Gaps
- No sourced 2025–26 postmortems on multi-game shared kits were retrieved. Store-policy specifics were also not researched (Apple and Google in-app purchase rules for cross-platform entitlements, and Roblox rules on off-platform purchases and account linking). These need dedicated research and a lawyer's review.
