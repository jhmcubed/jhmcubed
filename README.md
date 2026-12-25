# Jace Masters

Self-taught software developer in Colorado Springs, open to relocating anywhere in the US for the right role, or working remotely. Looking for a junior or entry-level software engineering role. I've been building and shipping my own projects since 2024, when I hand-coded the first version of my website. Today I work across Python, JavaScript/TypeScript, Rust and Java (and lately C++), build with AI coding agents every day, and back what I ship with automated tests and a deploy pipeline that won't publish a failing build.

Before software, I spent three-plus years in technical support and relay communications (T-Mobile, FirstSource): troubleshooting under pressure and explaining technical problems to people clearly.

Public source: [debrief](https://github.com/jhmcubed/debrief), [open-transmission](https://github.com/jhmcubed/open-transmission), [timeline](https://github.com/jhmcubed/timeline), [outside-plugin](https://github.com/jhmcubed/outside-plugin), [outstation](https://github.com/jhmcubed/outstation) (the trail camera and the relay), [bitcrush](https://github.com/jhmcubed/bitcrush) and [item-trail](https://github.com/jhmcubed/item-trail). The rest is private for now; I'm happy to walk through any of it on request. I also contribute to other people's projects: [90 merged pull requests to OpenScim](#open-source-contributions-openscim-and-runelites-plugin-hub).

**At a glance**

- **Real users:** [Outside](#outside-a-runelite-plugin-and-player-pages), my RuneLite plugin and its cloud backend, has 37 active users and more than 3,500 recorded boss fights uploaded for replay. 12 updates have gone through the Plugin Hub's review and been merged.
- **Live apps:** two React and TypeScript apps, [Debrief](https://debrief.outside.wiki) and [Open transmission](https://transmission.ghillie.wiki), deployed by CI only when their checks pass.
- **Tested:** 299 JUnit tests on the plugin, 260 on its backend, 114 and 134 on the two apps, and 599 Python unit tests plus six Playwright browser suites behind my own site's deploys.
- **Code review:** 90 pull requests merged into another developer's open-source project.

## Start here: two React apps, live

Both are React 19 and TypeScript (strict), tested with Vitest and Testing Library, and deployed to Cloudflare Pages by CI only when the checks pass. Each has its own README; more on both [below](#debrief-a-recorded-boss-fight-read-tick-by-tick).

| [Debrief](https://debrief.outside.wiki) | [Open transmission](https://transmission.ghillie.wiki) |
| --- | --- |
| [![Debrief on a Nex kill: its time, attacks, lost ticks and damage; the coach naming what is worth practising; outside.wiki's 3D replay on the playhead, above the timeline](images/debrief-still.jpg)](https://debrief.outside.wiki) | [![Open transmission playing mud: FL Studio's playlist, piano roll, scopes and mixer, laid out as FL lays them, under a moving playhead](images/open-transmission-still.jpg)](https://transmission.ghillie.wiki/mud) |
| A recorded boss fight, read tick by tick: a canvas timeline, recordings streamed through a Web Worker, two kills lined up phase by phase, a coach and an MCP server so Claude can study a fight with you. 114 tests; runs in Docker too. [Live](https://debrief.outside.wiki) · [source](https://github.com/jhmcubed/debrief) | My songs' own FL Studio projects, played in the browser (déjà vu and mud so far): my own `.flp` reader, every stem on one Web Audio clock, every mixer insert soloed or muted, the faders and automation moving. 134 tests. [Live](https://transmission.ghillie.wiki) · [source](https://github.com/jhmcubed/open-transmission) |

---

## Outside: a RuneLite plugin and player pages

**Java · Rust · TypeScript · Cloudflare Workers · 2026** · live at [outside.wiki](https://outside.wiki) · source: [plugin](https://github.com/jhmcubed/outside-plugin), [trail camera and relay](https://github.com/jhmcubed/outstation)

![The outside.wiki front page: a globe of the game world with players' live positions](images/outside-globe.png)

- A plugin published on RuneLite's Plugin Hub (RuneLite is the open-source client for Old School RuneScape). It sends a player's gear, skills, quests and achievements to their own page at `outside.wiki/<name>`. It has 37 active users and more than 3,500 recorded fights uploaded, and the plugin has 299 JUnit tests.
- The backend (about 14,800 lines of TypeScript, 260 tests) runs on Cloudflare Workers, with Durable Objects for each player's live channel and R2 for storage. Each page has its own key, and a player proves the name is theirs by checking against the game's official hiscores. Hiscores and kill history are kept in SQL (Cloudflare D1).
- The front page is a globe of the game world drawn on a canvas, showing where players are while they play.
- Since its December 14 update, it posts a player's fights and glimpses (a pet, a level, a new collection log slot) to their own Discord, each with a turning picture of the moment, drawn by the plugin.
- The plugin's side panel (Java Swing, RuneLite's own look), as the Plugin Hub's build has it: the Page tab (the page's settings and privacy, goals, Dink), the Model tab (capturing the player's 3D model for the page) and the Recordings tab (recorded fights, best times kept until beaten, kept for good, posted to Discord).

  <img src="images/plugin-panel-page.png" alt="The Outside plugin's panel, Page tab: proof status, Update my page, goals, who sees it, your characters, field reports with Dink, the register, the aether and the station key" width="240"> <img src="images/plugin-panel-model.png" alt="The Outside plugin's panel, Model tab: capture the character as a motion or a still for the page" width="240"> <img src="images/plugin-panel-recordings.png" alt="The Outside plugin's panel, Recordings tab: record my encounters, post to Discord, and the recorded fights and trips, each with its time, how it ended and whether it's on the page" width="240">


![A player's page on outside.wiki: their card, a recorded raid in the page's main viewer with their recorded fights under it, their character in 3D, and the item they're after with their odds so far](images/outside-player-page.png)

**The ⊂λ,ｍ⊙ trail camera**, a Rust desktop app for Windows (about 14,000 lines), streams a player's game window to their page through the same relay, with two-way chat, polls, the game's sound, redaction of parts of the screen, and clips of big moments sent to Discord. On the page the feed plays in the same viewer as recorded fights.

| The trail camera, rolling | What observers see on the player's page |
| --- | --- |
| <img src="images/trail-camera.png" alt="The ⊂λ,ｍ⊙ trail camera's window while rolling to one observer: the title, upload, the monitor showing what goes out, sound, chat and pings, the feed's chat" width="360"> | <img src="images/trail-camera-feed.png" alt="The feed on a player's outside.wiki page, in the same main viewer recorded fights play in, rolling to one observer, with the chat under it" width="440"> |

**Fight replays:** the plugin records a player's boss fights tick by tick (its recorder built on Mr Gnome's Encounter Recorder), and outside.wiki plays them back in 2D or 3D. The 3D scene is rebuilt in WebGL from the game's own files, which a Cloudflare Worker fetches from OpenRS2's archive and caches. Scrub through a fight, change its speed, see everyone's gear and hits tick by tick, save the recording or a video. [Watch one: a three-player Fractured Archive raid, from the first boss to the reward chest](https://outside.wiki/sburb/fight/UV0R_qgP1joM_F9P72cpAw).

![A recorded raid on outside.wiki, rebuilt in 3D from its ticks: three players at the reward chest, the raid's bosses along the timeline](images/fight-replay.png)

How the pieces connect:

```mermaid
flowchart LR
  P["RuneLite plugin<br/>(Java)"] -->|"stats, gear, quests<br/>HTTPS + per-page key"| R
  O["⊂λ,ｍ⊙ trail camera<br/>(Rust)"] -->|"live picture, sound, chat<br/>WebSocket"| R
  R["Relay<br/>Cloudflare Workers<br/>Durable Objects + R2"] --> W["outside.wiki/&lt;name&gt;<br/>player pages and globe"]
  H["Official hiscores"] -->|"name proof"| R
  W -->|"chat, polls"| R
```

## Open-source contributions: OpenScim and RuneLite's Plugin Hub

**JavaScript · Java · since November 2026** · [my merged pull requests to OpenScim](https://github.com/realkadera/OpenScim/pulls?q=is%3Apr+author%3Ajhmcubed+is%3Amerged) · [to the Plugin Hub](https://github.com/runelite/plugin-hub/pulls?q=is%3Apr+author%3Ajhmcubed+is%3Amerged)

- **[OpenScim](https://github.com/realkadera/OpenScim)**, another developer's open-source Old School RuneScape combat simulator, built in the browser: 90 of my pull requests merged since November 26. Boss mechanics checked against recorded kills and corrected (Vardorvis, the Leviathan, Araxxor and others), prayers, items, and the interface matched to the game's (the combat tab's tooltips, the setup window).
- **RuneLite's Plugin Hub:** 12 updates to the Outside plugin merged through the Hub's review, each one checked against the Hub's rules before it's submitted.

## Debrief: a recorded boss fight, read tick by tick

**React · TypeScript · Vite · Vitest · Web Workers · canvas · MCP · Workers AI · Docker · Cloudflare Pages · 2026** · live at [debrief.outside.wiki](https://debrief.outside.wiki) · [source](https://github.com/jhmcubed/debrief)

![Debrief on a slow Nex kill, with outside.wiki's 3D replay above the timeline following the playhead: the playhead dragged through the first minute, the wheel zooming in on one phase, a key stepping to the next stretch of lost ticks, a few seconds played at real speed, and the whole fight again](images/debrief.webp)

- outside.wiki's replays are for watching a fight; Debrief is for studying one. It names every attack from the weapon and its animation, finds the ticks when the weapon was ready and nothing happened, and lays the damage, the prayers and the boss's moves out on one timeline, with outside.wiki's 3D replay beside it following the playhead.
- Two kills of one boss line up phase by phase, the second drawn on the first's clock, so it shows where one was quicker. A boss's page reads every kill together: everyone's times, one player's trend, where they stood and how long each phase took.
- A recording streams through a Web Worker as it downloads, into typed-array columns handed back to the page without copying: the longest public fight, 9,775 ticks, reads in under half a second. The timeline's lanes are canvases redrawn outside React, so zooming and panning keep every frame.
- A coach turns a study into what's worth practising, every item counted from the ticks, and an [MCP server](https://github.com/jhmcubed/debrief#the-coach-and-claude) (eleven tools, run on your own computer) lets Claude or any MCP client ask about a player's fights. A short recap is written by a small model on Cloudflare Workers AI from the coach's numbers only, through a strict schema, so a recording can't inject a prompt; recaps are cached by a hash of their facts.
- 114 tests with Vitest, Testing Library and the MCP SDK's client: the rules pinned down on small hand-written recordings, real fights' numbers, and the views. Every view is a link. CI deploys to Cloudflare Pages only when the typecheck, tests and build pass.
- `docker compose up` runs it locally: a multi-stage image whose build runs the tests, served by unprivileged nginx with a health check, read-only and with no capabilities. CI builds the image and smoke-tests the running container on every push.

## Open transmission: my songs' FL Studio projects, played in the browser

**React · TypeScript · Vite · Vitest · Web Audio · AudioWorklet · canvas · Cloudflare Pages · 2026** · live at [transmission.ghillie.wiki](https://transmission.ghillie.wiki): [déjà vu](https://transmission.ghillie.wiki/deja-vu) and [mud](https://transmission.ghillie.wiki/mud) · [source](https://github.com/jhmcubed/open-transmission)

![Open transmission playing my song mud from bar 41, laid out as FL Studio is: the playhead crosses the playlist and the piano roll of the opened insert, a Serum synth's, with its plugin chain on the left, while the scopes and the mixer's meters move with the music](images/open-transmission.webp)

- FL Studio's project format is binary and undocumented, and it changes between versions. I wrote my own reader for it, first in Python for my drum-kit tools, then ported it to TypeScript with no dependencies and checked the port against the original on all 5,395 projects on my computer. Other readers exist; this one plays a song through its project, laid out as FL is (the playlist, channel rack, piano roll and mixer, with FL's keys and mouse): the arrangement drawn from the `.flp` in time with the release, every mixer insert soloed or muted from the stem FL rendered for it (following every route it sends on, as FL does), the faders and pan knobs working by FL's own fader law, the song's automation moving them as it plays, scopes reading what's heard, and any insert opened to show its plugin chain, its notes and one hit of a drum.
- Two songs so far: déjà vu (FL 26, 152 channels) and mud (FL 24, 92 channels), each made into its files by the same tool, and a front page listing both.
- The release and its stems (46 for déjà vu) are cut into segments on bar lines and scheduled to the sample on one Web Audio clock, with a calibration click that measures where each browser's decoder puts audio. A lookahead limiter in an AudioWorklet keeps the stems' sum under −1 dBTP, and decoded audio stays inside a memory budget (256 MB, 128 MB on a phone).
- A Node tool makes each song's files and checks every step before the next: the stems against the project's mixer, their sum against FL's own render (correlation 0.9996 at lag 0), the release lined up, and no path from my computer or street address in any file.
- Measured in headless Edge: the arrangement drawn 90–217 ms after the page opens, first sound 70 ms after a warm press, a solo heard 45 ms after it's pressed, and no late segment in 3 minutes of scripted seeking, zooming and looping. 134 tests with Vitest and Testing Library; CI checks the built site in a headless browser before Cloudflare Pages deploys it.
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
- **Testing:** 599 Python unit tests and six Playwright browser suites. I mapped and timed every check, then split the suites into sections that run only when a change reaches them, which cut the run time.
- A local dashboard (Python and JavaScript, about 150 JSON API routes; private) for managing releases: it writes every page a new song touches from that song's record, and handles audio bounces and the event log.

## ⊂λ,ｍ⊙ institute: a desktop shell for my tools

**Rust · WebView2 · Windows APIs · 2026**

- One window that holds my release dashboard, the local copy of the site and the live outside.wiki pages, each kept running in its own embedded browser view while another is shown. Built in Rust with tao, wry (WebView2) and a tray icon, with its own frame instead of Windows' title bar.
- Starts, stops and watches the local services it needs, launches FL Studio, the trail camera and RuneLite, and shows each one's state on the rail.
- A small JavaScript bridge lets the pages inside reach each other and the app (open a room, start a service, read FL Studio's play state); pages loaded from the internet are kept out of it.
- Optionally captures what Windows is playing (process loopback audio) so the dashboard's visuals react to it, only while that room is on screen.

## lmtls.Wrath: a game engine (private, early)

**C++23 · Direct3D 12 · HLSL · CMake · December 2026–present** · private for now; happy to walk through it

- A Windows open-world game engine I started in December 2026: Direct3D 12 rendering with HLSL shaders, its own physics, and a portable core that builds and tests on Linux as well as Windows. About 30,000 lines and 188 tests so far.
- Every runtime option is a switch that can be flipped live and compared A/B, and a headless runner lets tests and physics comparisons run without a window, writing their results as JSON.

---

## Skills

- **Languages:** Python, JavaScript, TypeScript, Rust, Java, C++, HTML/CSS, Bash, PowerShell
- **Front end:** React, TypeScript, Vite, Web Workers, Web Audio and AudioWorklet, HTML/CSS, canvas
- **Testing:** Vitest, Testing Library, Playwright, Python unittest, JUnit, Rust tests, Node's test runner
- **Pipelines and source control:** GitHub Actions, Git, pull requests
- **Cloud:** Cloudflare Workers, Durable Objects, R2, D1 (SQL), Workers AI, Cloudflare Pages, Docker
- **AI:** AI coding agents (Claude Code), prompt design, tool calling, multi-agent workflows
- **Graphics:** GLSL and HLSL shaders, Direct3D 12, OpenGL, OpenCL, WebGL
- **Also:** Node.js, Gradle, Windows and Linux

## How I work

I build with AI coding agents (Claude Code) as a daily part of my workflow: I set the design and the requirements, review what the agent writes, and hold it to tests and checks before anything ships. Every project above has its own README, notes and test suites, and I can walk through any part of it.

## Contact

Email and phone are on my résumé. I'm also reachable through this GitHub profile.
