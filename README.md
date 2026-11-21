# Jace Masters

Self-taught software developer in Colorado, moving to Detroit or Dallas–Fort Worth in February 2027. I've been building and shipping my own projects since 2024, when I hand-coded the first version of my website. Today I work across Python, JavaScript/TypeScript, Rust and Java, build with AI coding agents every day, and back what I ship with automated tests and a deploy pipeline that won't publish a failing build.

Before software, I spent three-plus years in technical support and relay communications (T-Mobile, FirstSource): troubleshooting under pressure and explaining technical problems to people clearly.

The source code for these projects is private for now; I'm happy to walk through any of it on request.

---

## Outside: a RuneLite plugin and player pages

**Java · Rust · TypeScript · Cloudflare Workers · 2026** · live at [outside.wiki](https://outside.wiki)

![The outside.wiki front page: a globe of the game world with players' live positions](images/outside-globe.png)

- A plugin published on RuneLite's Plugin Hub (RuneLite is the open-source client for Old School RuneScape). It sends a player's gear, skills, quests and achievements to their own page at `outside.wiki/<name>`. Used by a group of 8 players so far.
- The backend runs on Cloudflare Workers, with Durable Objects for each player's live channel and R2 for storage. Each page has its own key, and a player proves the name is theirs by checking against the game's official hiscores.
- The plugin's side panel (Java Swing, RuneLite's own look), its two tabs: the page's settings and privacy, and capturing the player's 3D model for the page.

  <img src="images/plugin-panel-page.png" alt="The Outside plugin's panel, Page tab: proof status, update and privacy controls, goal item, Dink webhook, the page's register" width="240"> <img src="images/plugin-panel-model.png" alt="The Outside plugin's panel, Model tab: capture the character as a still or in motion for the page" width="240">

- The front page is a globe of the game world drawn on a canvas, showing where players are while they play.

![A player's page on outside.wiki: stats, the outstation viewer and the activity log](images/outside-player-page.png)

**outstation**, a Rust desktop app, streams a player's game window to viewers on their page through the same relay, with two-way chat, polls, the game's sound, and redaction of parts of the screen.

| The app, transmitting | What a viewer sees on the page |
| --- | --- |
| ![The outstation app while transmitting: the picture going out, sound, chat and privacy settings](images/outstation-app.png) | ![The outstation viewer on a player's page: the live picture, a kill-count notification and chat](images/outstation-viewer.png) |

How the pieces connect:

```mermaid
flowchart LR
  P["RuneLite plugin<br/>(Java)"] -->|"stats, gear, quests<br/>HTTPS + per-page key"| R
  O["outstation app<br/>(Rust)"] -->|"live picture, sound, chat<br/>WebSocket"| R
  R["Relay<br/>Cloudflare Workers<br/>Durable Objects + R2"] --> W["outside.wiki/&lt;name&gt;<br/>player pages and globe"]
  H["Official hiscores"] -->|"name proof"| R
  W -->|"chat, polls"| R
```

## ghillie.wiki: my music website and its tooling

**JavaScript · Python · GitHub Actions · Playwright · 2024–present** · live at [ghillie.wiki](https://ghillie.wiki)

![ghillie.wiki's music page](images/ghillie-wiki.png)

- A single-page site with its own audio player, music-reactive canvas effects and an offline mode (a service worker).
- **[The listening room](https://ghillie.wiki/listen)** (desktop browsers): an interactive room drawn entirely in code on a canvas (about 16,000 lines of JavaScript; the only image file is the photo in the frame). The radio plays the music, and the room reacts to it through the Web Audio API: the screen's scope and spectrum, the instruments around the desk, the lights.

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
- **Testing:** Playwright, Python unittest, Rust tests, Node's test runner
- **Pipelines and source control:** GitHub Actions, Git, pull requests
- **Cloud:** Cloudflare Workers, Durable Objects, R2
- **AI:** AI coding agents (Claude Code), prompt design, tool calling, multi-agent workflows
- **Also:** WebAssembly, WebGL, Node.js, Gradle, Windows and Linux

## How I work

I build with AI coding agents (Claude Code) as a daily part of my workflow: I set the design and the requirements, review what the agent writes, and hold it to tests and checks before anything ships. Every project above has its own README, notes and test suites, and I can walk through any part of it.

## Contact

Email and phone are on my résumé. I'm also reachable through this GitHub profile.
