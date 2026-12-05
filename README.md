# Jace Masters

Self-taught software developer in Colorado Springs, open to relocating anywhere in the US (free to move from February 2027) or working remotely. Looking for an entry-level software developer role. I've been building and shipping my own projects since 2024, when I hand-coded the first version of my website. Today I work across Python, JavaScript/TypeScript, Rust and Java, build with AI coding agents every day, and back what I ship with automated tests and a deploy pipeline that won't publish a failing build.

Before software, I spent three-plus years in technical support and relay communications (T-Mobile, FirstSource): troubleshooting under pressure and explaining technical problems to people clearly.

Public source: [outside-groups](https://github.com/jhmcubed/outside-groups), [debrief](https://github.com/jhmcubed/debrief), [open-transmission](https://github.com/jhmcubed/open-transmission), [timeline](https://github.com/jhmcubed/timeline), [outside-plugin](https://github.com/jhmcubed/outside-plugin), [outstation](https://github.com/jhmcubed/outstation), [bitcrush](https://github.com/jhmcubed/bitcrush) and [item-trail](https://github.com/jhmcubed/item-trail). The rest is private for now; I'm happy to walk through any of it on request. I also contribute to other people's projects: [78 merged pull requests to OpenScim](#open-source-contributions-openscim-and-runelites-plugin-hub).

## Start here: two React apps, live

Both are React 19 and TypeScript (strict), tested with Vitest and Testing Library, and deployed to Cloudflare Pages by CI only when the checks pass. Each has its own README; more on both [below](#debrief-a-recorded-boss-fight-read-tick-by-tick).

| [Debrief](https://debrief.outside.wiki) | [Open transmission](https://transmission.ghillie.wiki/deja-vu) |
| --- | --- |
| [![Debrief on a Nex kill: the 3D replay above a timeline of phases, attacks, lost ticks and damage](images/debrief-still.jpg)](https://debrief.outside.wiki) | [![Open transmission playing déjà vu: the arrangement's tracks of clips under a moving playhead](images/open-transmission-still.jpg)](https://transmission.ghillie.wiki/deja-vu) |
| A recorded boss fight, read tick by tick: a canvas timeline, recordings streamed through a Web Worker, two kills lined up phase by phase, a coach and an MCP server so Claude can study a fight with you. 112 tests; runs in Docker too. [Live](https://debrief.outside.wiki) · [source](https://github.com/jhmcubed/debrief) | One of my songs' FL Studio project, played in the browser: my own `.flp` reader, 46 stems on one Web Audio clock, every mixer insert soloed or muted. 129 tests. [Live](https://transmission.ghillie.wiki/deja-vu) · [source](https://github.com/jhmcubed/open-transmission) |

---

## Outside: a RuneLite plugin and player pages

**Java · Rust · TypeScript · Cloudflare Workers · 2026** · live at [outside.wiki](https://outside.wiki) · source: [plugin](https://github.com/jhmcubed/outside-plugin), [outstation and relay](https://github.com/jhmcubed/outstation)

![The outside.wiki front page: a globe of the game world with players' live positions](images/outside-globe.png)

- A plugin published on RuneLite's Plugin Hub (RuneLite is the open-source client for Old School RuneScape). It sends a player's gear, skills, quests and achievements to their own page at `outside.wiki/<name>`. 22 players have pages so far, and the plugin has 169 JUnit tests.
- The backend runs on Cloudflare Workers, with Durable Objects for each player's live channel and R2 for storage. Each page has its own key, and a player proves the name is theirs by checking against the game's official hiscores. Hiscores and kill history are kept in SQL (Cloudflare D1).
- The front page is a globe of the game world drawn on a canvas, showing where players are while they play.
- The plugin's side panel (Java Swing, RuneLite's own look), its two tabs: the page's settings and privacy, and capturing the player's 3D model for the page.

  <img src="images/plugin-panel-page.png" alt="The Outside plugin's panel, Page tab: proof status, update and privacy controls, goal item, Dink webhook, the page's register" width="240"> <img src="images/plugin-panel-model.png" alt="The Outside plugin's panel, Model tab: capture the character as a still or in motion for the page" width="240">


![A player's page on outside.wiki: stats, the outstation viewer and the activity log](images/outside-player-page.png)

**outstation**, a Rust desktop app, streams a player's game window to viewers on their page through the same relay, with two-way chat, polls, the game's sound, and redaction of parts of the screen.

| The app, transmitting | What a viewer sees on the page |
| --- | --- |
| ![The outstation app while transmitting: the picture going out, sound, chat and privacy settings](images/outstation-app.png) | ![The outstation viewer on a player's page: the live picture, a kill-count notification and chat](images/outstation-viewer.png) |

**Fight replays:** the plugin records a player's boss fights tick by tick (its recorder built on Mr Gnome's Encounter Recorder), and outside.wiki plays them back in 2D or 3D. The 3D scene is rebuilt in WebGL from the game's own files, which a Cloudflare Worker fetches from OpenRS2's archive and caches. Scrub through a fight, change its speed, see everyone's gear and hits tick by tick, save the recording or a video. [Watch one: a three-player Fractured Archive raid, from the first boss to the reward chest](https://outside.wiki/sburb/fight/UV0R_qgP1joM_F9P72cpAw).

![A recorded raid on outside.wiki, rebuilt in 3D from its ticks: three players at the reward chest as Ascension crossbows come out of it, the raid's bosses along the timeline](images/fight-replay.png)

How the pieces connect:

```mermaid
flowchart LR
  P["RuneLite plugin<br/>(Java)"] -->|"stats, gear, quests<br/>HTTPS + per-page key"| R
  O["outstation app<br/>(Rust)"] -->|"live picture, sound, chat<br/>WebSocket"| R
  R["Relay<br/>Cloudflare Workers<br/>Durable Objects + R2"] --> W["outside.wiki/&lt;name&gt;<br/>player pages and globe"]
  H["Official hiscores"] -->|"name proof"| R
  W -->|"chat, polls"| R
```

## Open-source contributions: OpenScim and RuneLite's Plugin Hub

**JavaScript · Java · since November 2026** · [my merged pull requests to OpenScim](https://github.com/realkadera/OpenScim/pulls?q=is%3Apr+author%3Ajhmcubed+is%3Amerged) · [to the Plugin Hub](https://github.com/runelite/plugin-hub/pulls?q=is%3Apr+author%3Ajhmcubed+is%3Amerged)

- **[OpenScim](https://github.com/realkadera/OpenScim)**, another developer's open-source Old School RuneScape combat simulator, built in the browser: 78 of my pull requests merged since November 26. Boss mechanics checked against recorded kills and corrected (Vardorvis, the Leviathan, Araxxor and others), prayers, items, and the interface matched to the game's (the combat tab's tooltips, the setup window).
- **RuneLite's Plugin Hub:** 10 updates to the Outside plugin merged through the Hub's review, each one checked against the Hub's rules before it's submitted.

## Outside groups: friends' accounts side by side

**React · TypeScript · Vite · Vitest · Cloudflare Pages · 2026** · live at [outside-groups.pages.dev](https://outside-groups.pages.dev) · [source](https://github.com/jhmcubed/outside-groups)

![Outside groups: five players picked from Outside, their totals side by side, the best in each row lit](images/outside-groups.png)

- A React and TypeScript app on outside.wiki's public data: pick up to eight players and compare totals, every skill, kill counts and personal bests (the best in each row lit), with a feed of what the group's been doing lately.
- One reusable table component draws all four comparisons from rows that say how a value is shown, what decides the winner (experience behind a level; total level ranked as the game's hiscores rank it) and whether lower is better.
- The board lives in the address, so it can be shared as a link, and it refreshes every five minutes. A player whose page fails to load is named and the rest still show.
- 36 tests with Vitest and Testing Library, covering the comparison logic, the relay client's paging, and the whole app against a fake relay. GitHub Actions runs them with the type check and build on every push, and Cloudflare Pages deploys from `main`.

## Debrief: a recorded boss fight, read tick by tick

**React · TypeScript · Vite · Vitest · Web Workers · canvas · MCP · Workers AI · Docker · Cloudflare Pages · 2026** · live at [debrief.outside.wiki](https://debrief.outside.wiki) · [source](https://github.com/jhmcubed/debrief)

![Debrief on a slow Nex kill, with outside.wiki's 3D replay above the timeline following the playhead: the playhead dragged through the first minute, the wheel zooming in on one phase, a key stepping to the next stretches of lost ticks, a few seconds played, and the whole fight again](images/debrief.webp)

- outside.wiki's replays are for watching a fight; Debrief is for studying one. It names every attack from the weapon and its animation, finds the ticks when the weapon was ready and nothing happened, and lays the damage, the prayers and the boss's moves out on one timeline, with outside.wiki's 3D replay beside it following the playhead.
- Two kills of one boss line up phase by phase, the second drawn on the first's clock, so it shows where one was quicker. A boss's page reads every kill together: everyone's times, one player's trend, where they stood and how long each phase took.
- A recording streams through a Web Worker as it downloads, into typed-array columns handed back to the page without copying: the longest public fight, 9,775 ticks, reads in under half a second. The timeline's lanes are canvases redrawn outside React, so zooming and panning keep every frame.
- A coach turns a study into what's worth practising, every item counted from the ticks, and an [MCP server](https://github.com/jhmcubed/debrief#the-coach-and-claude) (eleven tools, run on your own computer) lets Claude or any MCP client ask about a player's fights. A short recap is written by a small model on Cloudflare Workers AI from the coach's numbers only, through a strict schema, so a recording can't inject a prompt; recaps are cached by a hash of their facts.
- 112 tests with Vitest, Testing Library and the MCP SDK's client: the rules pinned down on small hand-written recordings, real fights' numbers, and the views. Every view is a link. CI deploys to Cloudflare Pages only when the typecheck, tests and build pass.
- `docker compose up` runs it locally: a multi-stage image whose build runs the tests, served by unprivileged nginx with a health check, read-only and with no capabilities. CI builds the image and smoke-tests the running container on every push.

## Open transmission: one of my songs' FL Studio project, played in the browser

**React · TypeScript · Vite · Vitest · Web Audio · AudioWorklet · canvas · Cloudflare Pages · 2026** · live at [transmission.ghillie.wiki/deja-vu](https://transmission.ghillie.wiki/deja-vu) · [source](https://github.com/jhmcubed/open-transmission)

![Open transmission playing my song déjà vu from bar 33: the playhead crosses the arrangement's clips, drawn with their notes and waveforms, and the mixer's meters move; the kick's insert is opened, showing its plugin chain and its notes, then soloed, and everything else in the mixer goes quiet](images/open-transmission.webp)

- FL Studio's project format is binary and undocumented, and it changes between versions. I wrote my own reader for it, first in Python for my drum-kit tools, then ported it to TypeScript with no dependencies and checked the port against the original on all 5,395 projects on my computer. Other readers exist; this one plays a song through its project: the arrangement drawn from the `.flp` in time with the release, every mixer insert soloed or muted from the stem FL rendered for it, and any insert opened to show its plugin chain, its notes and one hit of a drum.
- The release and 46 stems are cut into segments on bar lines and scheduled to the sample on one Web Audio clock, with a calibration click that measures where each browser's decoder puts audio. A lookahead limiter in an AudioWorklet keeps the stems' sum under −1 dBTP, and decoded audio stays inside a memory budget (256 MB, 128 MB on a phone).
- A Node tool makes each song's files and checks every step before the next: the stems against the project's mixer, their sum against FL's own render (correlation 0.9996 at lag 0), the release lined up, and no path from my computer or street address in any file.
- Measured in headless Edge: the arrangement drawn 90–217 ms after the page opens, first sound 70 ms after a warm press, a solo heard 45 ms after it's pressed, and no late segment in 3 minutes of scripted seeking, zooming and looping. 129 tests with Vitest and Testing Library; CI checks the built site in a headless browser before Cloudflare Pages deploys it.
- Its timeline engine is the one Debrief uses, split out as a package of its own: [timeline](https://github.com/jhmcubed/timeline).

## Bitcrush: the game's software renderer, on the GPU

**Java · GLSL · OpenCL · OpenGL · 2026** · [source](https://github.com/jhmcubed/bitcrush) · waiting on RuneLite's upcoming GPU API before it can go on the Plugin Hub

| The game's own software renderer: 50 FPS | Bitcrush: the same picture on the GPU, 166 FPS |
| --- | --- |
| ![The same scene drawn by Old School RuneScape's own software renderer, at its 50 frame-a-second cap](images/bitcrush-off.png) | ![The same scene drawn by Bitcrush on the GPU, matching the software renderer's look at 166 frames a second](images/bitcrush.png) |

Up close, with RuneLite's GPU plugin for comparison: Bitcrush keeps the game's hard pixel edges and stepped shading, where the GPU plugin smooths them.

![Close-ups of the same spot: the game's renderer and Bitcrush match; the GPU plugin is smoother](images/bitcrush-detail.png)

- A RuneLite plugin that reproduces Old School RuneScape's 2007-era software renderer on the graphics card, pixel for pixel: vertices snapped to whole pixels, lighting stepped in the game's palette, textures stepped every 8 pixels, faces drawn in the game's own order. Players keep the classic look and gain the GPU's draw distance and an unlocked frame rate.
- The renderer is a set of GLSL compute and fragment shaders (with OpenCL paths), built on RuneLite's open-source GPU plugin and reworked to follow the game's own drawing routines, down to how it adds up a triangle's edges in floating point.
- Checked by a harness that draws test scenes twice, once on the GPU and once by a reference written from the game's routines, and compares every pixel; then compared side by side with the game's own renderer.

## Item Trail: where every item went

**Java · JUnit · 2026** · [source](https://github.com/jhmcubed/item-trail) · in progress: unit-tested, in-game testing next

- A RuneLite plugin that records everything that leaves a player's inventory or worn gear and why: dropped (with the tile and the time left before it despawns), sold, eaten, stored, used, turned into something else, or lost on death. Hovering an empty slot says what was there and what happened to it.
- It never guesses: a cause is recorded only when something it saw says so (the menu option clicked, a store gaining the item at the same moment, the item appearing on the ground, the chat). Otherwise the entry says "gone, no cause seen."
- Unit tests for the trail's logic and the panel, and a script that checks the source against the Plugin Hub's rules before it's submitted.

## ghillie.wiki: my music website and its tooling

**JavaScript · Python · GitHub Actions · Playwright · 2024–present** · live at [ghillie.wiki](https://ghillie.wiki)

![ghillie.wiki's music page](images/ghillie-wiki.png)

- A single-page site with its own audio player, music-reactive canvas effects and an offline mode (a service worker).
- **[The listening room](https://ghillie.wiki/listen)** (desktop browsers): an interactive room drawn entirely in code on a canvas (about 16,000 lines of JavaScript; the only image file is the photo in the frame). The radio plays the music, and the room reacts to it through the Web Audio API: the screen's scope and spectrum, and the instruments around the desk.

  ![The listening room on ghillie.wiki: a dithered pixel-art room around a radio receiver, drawn on a canvas](images/listening-room.png)

- **Deploy pipeline (GitHub Actions):** every push runs the site checks and unit tests, minifies files, stamps cache-busting versions, uploads the site, then checks it live. If a check fails, the deploy stops and the live site stays as it was.
- **Generated content:** each release's facts live in one JSON record, and Python tools write every page that release touches from it. The deploy refuses a page that was edited by hand and has drifted from its record.
- **Testing:** Python unit tests and six Playwright browser suites. I mapped and timed every check, then split the suites into sections that run only when a change reaches them, which cut the run time.
- A local dashboard (Python and JavaScript) for managing releases: new songs from templates, audio bounces and the event log.

## jute and bale: audio plugins in Rust

**Rust · WebAssembly · WebGL · 2026**

![jute's main page: two wavetable oscillators, the table's grains in 3D, the sub, filters and output](images/jute-main.png)

![bale's window reading a riddim through its press: loudness, each band's share, the kick over the sub and what more drive would buy](images/bale-window.png)

- **jute** (first picture) is a wavetable synthesizer and **bale** (second) is a mastering plugin with live loudness, band and kick readouts. Both are built in Rust as CLAP and VST3 plugins for FL Studio on Windows; jute also builds on macOS.
- About 70 Rust test files render audio and compare it against stored references. A frozen record of every saved parameter fails the build if a change would break users' saved projects.
- I compiled the audio engine to WebAssembly so it runs in a browser, and measured its speed and accuracy against the native build: bale's output differs from the native plugin by less than −127 dBFS, far below anything audible.

## ⊂λ,ｍ⊙ institute: a desktop shell for my tools

**Rust · WebView2 · Windows APIs · 2026**

![The institute's front room: a rail of rooms, programs and services, and a tile for each](images/institute.png)

- One window that holds my release dashboard, the local copy of the site, bale's browser build and the live outside.wiki pages, each kept running in its own embedded browser view while another is shown. Built in Rust with tao, wry (WebView2) and a tray icon, with its own frame instead of Windows' title bar.
- Starts, stops and watches the local services it needs, launches FL Studio, jute, the outstation and RuneLite, and shows each one's state on the rail.
- A small JavaScript bridge lets the pages inside reach each other and the app (open a room, start a service, read FL Studio's play state); pages loaded from the internet are kept out of it.
- Optionally captures what Windows is playing (process loopback audio) so the dashboard's visuals react to it, only while that room is on screen.

---

## Skills

- **Languages:** Python, JavaScript, TypeScript, Rust, Java, HTML/CSS, Bash, PowerShell
- **Front end:** React, TypeScript, Vite, Web Workers, Web Audio and AudioWorklet, HTML/CSS, canvas
- **Testing:** Vitest, Testing Library, Playwright, Python unittest, JUnit, Rust tests, Node's test runner
- **Pipelines and source control:** GitHub Actions, Git, pull requests
- **Cloud:** Cloudflare Workers, Durable Objects, R2
- **AI:** AI coding agents (Claude Code), prompt design, tool calling, multi-agent workflows
- **Graphics:** GLSL shaders, OpenGL, OpenCL, WebGL
- **Also:** WebAssembly, Node.js, Gradle, Windows and Linux

## How I work

I build with AI coding agents (Claude Code) as a daily part of my workflow: I set the design and the requirements, review what the agent writes, and hold it to tests and checks before anything ships. Every project above has its own README, notes and test suites, and I can walk through any part of it.

## Contact

Email and phone are on my résumé. I'm also reachable through this GitHub profile.
