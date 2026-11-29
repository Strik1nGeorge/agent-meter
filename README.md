<p align="center">
  <img src="public/icon.svg" width="72" alt="">
</p>

<h1 align="center">Agent Meter</h1>

<p align="center">
  Codex + Claude Code usage and quota at a glance — a local dashboard and a glassy desktop widget for Windows and macOS.
</p>

<p align="center">
  <img alt="Windows 10 / 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=flat-square">
  <img alt="macOS 13.5+" src="https://img.shields.io/badge/macOS-13.5%2B-1D1D1F?style=flat-square&logo=apple&logoColor=white">
  <img alt="Node.js 22+" src="https://img.shields.io/badge/Node.js-22%2B-3C873A?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="Zero npm dependencies" src="https://img.shields.io/badge/npm%20dependencies-0-34C759?style=flat-square">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-6E6E73?style=flat-square">
</p>

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="docs/images/widget-hover-en.png" width="640" alt="Desktop widget: a pet and nested quota rings for Codex and for Claude, the 5-hour window outside and the 7-day window inside, with the 5-hour percentage and reset time in the middle and a small tick on each ring marking even pace; hovering Claude shows its card with every quota window marked by its ring, each with its forecast (the 5 hours in red, running out before their reset), what its agents are doing, today's usage and the latest model">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/dashboard-dark-en.png">
    <img src="docs/images/dashboard-light-en.png" width="880" alt="Dashboard: account quotas, each window with a pace tick, a forecast and a burndown chart, then a usage summary and a seven-day usage chart">
  </picture>
  <br>
  <sub>Screenshots use demo data.</sub>
</p>

## Highlights

- 🪟 **Desktop widget for Windows and macOS** — a glass strip with brand-colored nested rings per platform (5-hour outside, 7-day inside; the middle shows the 5-hour number and reset time, or the 7-day one at a click), a pace tick on each ring, and a pet that works, rests and falls asleep with its agents; hover for details and forecasts, and drop it on a side of the screen for a column.
- ⏱️ **Pace forecast** — see whether each quota window will last until its reset at your pace so far, or when it would run out, with a burndown chart per window on the dashboard.
- 📊 **Dashboard** — account quotas, token usage, cache hit rate, a seven-day chart, usage by model, thinking effort or project, and every agent session, in light or dark.
- 🔒 **Local only** — reads your own Codex / Claude Code logs, binds to 127.0.0.1, never stores prompts or credentials.
- 📌 **Stays out of the way** — one-click pin, snaps to screen edges, restarts its own service if it stops.
- 🌐 **English / 中文** — the dashboard follows your browser language and the widget your system language; both switch with one click.

## Quick start

You need:
- Windows 10/11, or macOS 13.5 or later;
- Node.js 22 or newer (24.5+ recommended on Windows): install it from [nodejs.org](https://nodejs.org/), with `winget install OpenJS.NodeJS.LTS` on Windows or `brew install node` on a Mac, and check it with `node --version`;
- Codex and/or Claude Code used on this machine.

**Get the code:** run `git clone https://github.com/Strik1nGeorge/agent-meter.git`, then `cd agent-meter`. Or download the ZIP from the green *Code* button on GitHub and unzip it. The Node backend has no npm dependencies.

**Dashboard:**
- Windows: right-click `start.ps1` and choose *Run with PowerShell*, or run `powershell -ExecutionPolicy Bypass -File .\start.ps1` in the project folder; `stop.ps1` stops the service it started.
- macOS: run `./start.sh` in the project folder; `./stop.sh` stops the service it started.

Either one starts the service in the background and opens your browser. You can also run `node server.mjs` directly, open http://127.0.0.1:4318, and press Ctrl+C to stop. To use another port, see [Settings](#settings).

**Desktop widget:**
- Windows: build it with `powershell -ExecutionPolicy Bypass -File desktop/build.ps1`, then launch `desktop\bin\AgentHUD.exe`. You can pin a shortcut to it on the desktop or taskbar, and a shortcut in your Startup folder (press Win+R and enter `shell:startup`) starts it when you sign in.
- macOS: build it with `sh macos/build.sh`, which needs Apple's command line tools (`xcode-select --install`), then run `open "macos/bin/Agent Meter.app"`. See [macOS desktop widget](#macos-desktop-widget).

The widget starts the local service by itself, so you don't need to run the start script first.

The dashboard's top-right corner switches language (EN / 中), switches appearance (system / light / dark) and opens a compact window (whether it stays on top is up to your OS/browser). The language follows your browser until you pick one, and the choice is saved; status text sent by the local service is translated too.

## Rust backend preview

`rust/` holds the same local service written in Rust. It runs the same dashboard and the macOS and Windows widgets, and needs no Node.js at run time. It's still a preview: the launchers use Node by default, building Rust doesn't switch anything, and Rust runs only when `AGENT_METER_BACKEND=rust` is set.

Stop the running service with `stop.ps1` or `stop.sh` first, then build and start it:

```sh
cargo build --release --locked --manifest-path rust/Cargo.toml
AGENT_METER_BACKEND=rust ./start.sh
```

On Windows, run the same `cargo build`, then `$env:AGENT_METER_BACKEND = 'rust'; .\start.ps1`. When a widget restarts the service, it uses the environment the widget itself started with, and goes back to Node if the variable isn't there; on Windows, set it as a user environment variable and reopen the widget. To go back to Node, stop the service and start it without the variable. To compare the two side by side, give one of them another `PORT` (see [Settings](#settings) for pointing a widget at another port). The dashboard files are compiled into the Rust binary, so run `cargo build` again after `git pull` to get dashboard updates.

- **What's missing compared with Node:** the Claude desktop account connection (see below), so Claude quota doesn't show if you only use the Claude desktop app. The Claude Code CLI status line still works.
- Rust reads Codex and Claude Code sessions incrementally, and keeps the Codex App Server quota with its fallback to session snapshots. `/api/snapshot` still returns the same per-request usage records as Node; the dashboard asks `/api/snapshot?view=summary` for totals by session, day, model and reasoning effort, and the widgets fetch only quotas and activity.
- Rust keeps its data in `.data/rust/`: statistics, session metadata and index cursors, never raw messages or credentials. `AGENT_HUD_DATA_DIR` picks another folder. The two backends don't share data: quota history doesn't carry over between them, and going back to Node needs no migration.
- The dashboard's *Data sources* page installs the Rust status line for the Claude CLI. It won't replace a status line that's already set, Node's included, so remove that one first. To remove the Rust status line, run `claude-disconnect` with the same binary (pass the same data folder if you gave one when connecting). Rust doesn't read the Claude desktop app's credentials and reports `desktopConnection.status` as `unsupported`. The desktop connection is only in the Node backend; it uses the desktop app's internal interface, which isn't an [authentication method Anthropic supports for third parties](https://code.claude.com/docs/en/legal-and-compliance#authentication-and-credential-use).

## Updating, stopping and uninstalling

**Updating:** run `git pull` in the project folder, or download the new version and copy it over the old one, keeping the `.data` folder (it holds your quota history and the widget's position). Then:
- Restart the service with `stop.ps1` or `./stop.sh`. A running widget brings it back on the new version within seconds; otherwise run the start script.
- Rebuild the widget. On Windows, quit it from its ⋯ menu, run `desktop/build.ps1` and start it again. On a Mac, run `sh macos/build.sh`, which quits the running copy, then open the app again.

**Stopping everything:** quit the widget first, from its ⋯ menu or from the tray or menu-bar icon, because it restarts the service whenever it finds it stopped. Then run `stop.ps1` or `./stop.sh`.

**Uninstalling:**
1. Stop everything as above.
2. Remove the widget from wherever you start it: your shortcuts on Windows, or *System Settings → General → Login Items* on a Mac.
3. If you installed the Claude status-line bridge, run `node scripts/connect-claude.mjs --remove`. It leaves backups named `settings.json.agent-hud-*.bak` in `~/.claude`, which you can delete.
4. On a Mac, if you answered *Always Allow* to the Keychain question, open Keychain Access, find *Claude Safe Storage* and remove `security` from its *Access Control* list.
5. Delete the project folder. Agent Meter keeps its own files in the folder's `.data`. macOS may also keep a small preferences file for the app, `~/Library/Preferences/com.agentmeter.widget.plist`.

## Data and counting

- Codex: incrementally reads `~/.codex/sessions/**/*.jsonl` and takes titles from `session_index.jsonl`. Uses per-request `token_usage_record` usage when present, falling back to diffs of cumulative `token_count` values on older versions. Deduplicates by response ID, excludes records inherited from other threads, and recognizes parent/child agents.
- Claude Code: incrementally reads `~/.claude/projects/**/*.jsonl`. Merges streamed records of the same response by message ID, deduplicates across copied/resumed sessions, and reads sub-agent files.
- Input includes cache reads and writes; output includes reasoning. Cache and reasoning are never added to the total a second time. The cross-platform total is `input + output`.
- *Usage by model* adds up each request under the model that served it, so a session that switched models is split between them. It follows the time range, platform filter and system-agent switch.
- *By effort* groups the same requests by model and thinking effort, as each client recorded it: Claude Code writes the level on every reply, Codex on every turn. Each row is one level on one model, with the model named under the level, so the same level on two models (or Codex's and Claude Code's `xhigh`) stays separate. The thinking-tokens column is the reasoning share of output; requests from client versions that didn't record a level show as *Not recorded*.
- *By project* totals each project, meaning the folder a session ran in. Only the folder's name reaches the browser, so two folders with the same name count as one project. A project used from both platforms shows both marks and a bar split by platform colour. Lists longer than ten rows show the top eight and fold the rest into one row that states their combined total.
- System review agents are hidden by default; turn them on below the table. Their token records do not equal subscription quota usage.
- Counts cover sessions on this machine that haven't been archived. It is not all of your cloud activity and not a bill. "Recently active" means a record in the last 2 minutes, not process detection.
- Date ranges and charts use the America/New_York time zone. Account quotas always follow each platform's own windows and ignore the token date filter.

## Codex account quota

Refreshed every minute through the official App Server's read-only `account/rateLimits/read`, without making model requests. It reuses Codex's own sign-in; the app never reads, stores or prints login secrets. When the connection fails it shows the real quota snapshot from your latest session, labelled with its source and time. Past the reset time it shows "waiting for update" instead of assuming 100%.

On a Mac it looks for Codex inside Codex.app or ChatGPT.app (in `/Applications` or `~/Applications`), then in the usual install folders (`/opt/homebrew/bin`, `/usr/local/bin`, `~/.local/bin`), then on your `PATH`. Set `CODEX_BINARY` to point at the Codex executable and `CODEX_HOME` to choose the sessions folder. `AGENT_HUD_DISABLE_RPC=1` uses local snapshots only.

Reference: [Codex App Server documentation](https://learn.chatgpt.com/docs/app-server).

## Quota pace

Every quota window gets the same pace reading in the dashboard and in the widget:
- **Tick:** a small mark on each bar and ring where the remaining share would be with even use across the window. A bar or arc that stops short of its tick is running ahead of pace; one that reaches past it has quota to spare.
- **Forecast:** the window's average rate so far, from 100% at its start to the latest reading, carried on. It gives either the time the window runs out and how long that is before its reset (in red), or the share left when it resets. Nothing is forecast in the first tenth of a window (30 minutes of a 5-hour window, about 17 hours of a week) or once it is used up. A 5-hour window held at zero by an exhausted week shows that reason instead.
- **Burndown:** on the dashboard, each window from its start to its reset: even use as a dashed diagonal, the readings so far as a solid line, and the forecast as a dotted line. Model-specific windows, such as Claude's Opus week, get a compact row with their tick and forecast instead.

The readings come from every quota read the local service makes, plus the quota snapshot Codex writes into its logs with each request, so Codex's history reaches back to the start of each window. Claude's begins when the service first reads it. They are kept in `.data/quota-history.json`, only as changes in the remaining percentage, and windows that reset more than an hour ago are dropped.

## Windows desktop widget

<img src="docs/images/widget-docked-en.png" width="200" align="right" alt="The widget docked against the left edge of the screen as a column: Codex's pet and rings, Claude's pet and rings, then the language, pin and menu buttons">

The widget runs `desktop/bin/AgentHUD.exe` directly and brings the local quota service back on its own. Earlier versions launched through `Agent HUD.vbs` and `start-widget.ps1`, which antivirus software (Norton) quarantined, so the entry point no longer depends on scripts. On the first run of a freshly built exe, some antivirus products hold it for tens of seconds while scanning.

The widget is a 246 × 52 DIP glass strip in the style of Windows 11's acrylic. It blurs whatever is behind it live, then adds a light tint, a fine grain, a soft gloss across the top, a bright highlight along the top edge and a faint darker outline. Windows' own acrylic backdrop isn't used, because Windows only draws it on the focused window and the widget never takes focus; the blur works either way. It uses Windows 11's native rounded corners, scales with Windows display scaling, and follows the Windows app light/dark theme (matching the dashboard). With Windows transparency effects off it switches to an opaque background without the grain. Each platform gets a tile: its pet and its rings in the brand's colors (Codex's blue-violet gradient, Claude's clay orange).

Each platform has a pet, and its pose says what that platform's agents are doing. Codex's is a blue-violet cloud with a `>_` mouth; Claude's is an orange blob with a sparkle on a sprout.
- **Working:** it hops while an agent is working, meaning a session wrote to its log in the last two minutes and hasn't finished its turn. Claude's sparkle spins and Codex's cursor blinks.
- **Idle:** it breathes and blinks.
- **Low:** when either ring is under 20% it gets sleepy and sweats.
- **Out of quota:** when any quota window is used up, it melts flat and falls asleep with drifting "z z Z".
- **Offline:** when the local service is offline, it greys out.

Animations pause while the widget is hidden and follow Windows' *Animation effects* setting.

Hover a pet or ring for that platform's card:
- every quota window it reports, each marked with the ring it's drawn as (outer or inner) and shown with its bar and pace tick, reset countdown and date, and its [pace forecast](#quota-pace);
- what its agents are doing and how many sessions are active;
- today's tokens and requests, and the latest model and thinking effort;
- where the quota came from and how fresh it is.

Drag empty space to move it. On release it snaps to the edge of the screen's work area when close. Dropped against the left or right edge, it turns into a 58 × 260 DIP column, pets above rings and buttons below, and its cards and menu open toward the screen; dragged away from the edge, it becomes a strip again. It remembers the monitor, relative position and layout. Restored positions avoid the taskbar and gaps between monitors, are corrected after display or scaling changes, and fall back to the primary screen if the original one is gone. Both the ⋯ menu and the tray menu offer *Reset widget position*.

Each platform's outer ring is its 5-hour window, and the thinner ring inside it is the account-wide 7-day window; model-specific windows, such as Claude's Opus week, are listed in the card. The middle shows the 5-hour window's remaining percentage (red below 20%) with its reset time under it. Click either ring to switch every ring's middle to the 7-day window, and again to switch back; the choice is remembered, and the ring whose number is in the middle is drawn at full strength. Reset times read as the clock time within a day ("14:30"), the weekday within the coming week ("Thu"), otherwise the date ("11/24"). A plan with a single window, such as ChatGPT's free plan with its 30-day window, gets a single ring. A small tick across each ring marks where even use would leave it now; a window about to run out also says so to screen readers. Under the number the ring reads "Offline" when the local service is offline, and "left" when the platform gives no reset time. Local snapshots are read every 5 seconds; Codex's official quota is normally queried about once a minute and Claude's desktop quota about every 5 minutes, and both may lag when connections fail. An unknown time is never shown as "just now".

A solid blue pin means always-on-top; a hollow pin with a slash means not pinned. Click the pin once to pin, again to unpin. The ⋯ at the end of the strip opens the menu: toggle always-on-top, open the dashboard or the Codex / Claude usage pages, hide to the tray, reset the position, or quit.

The widget comes in English and Chinese. By default it follows the Windows display language; the **EN** / **中** button left of the pin (or *Switch to English* / *切换到中文* in the tray menu) changes it on the spot, and the choice is saved. Status text that the local service sends (quota sources, connection messages) is translated too.

When the local service is offline the edge turns orange and the widget shows "Offline"; after two failed reads in a row it restarts the service with `start.ps1` (at most once a minute). Rings aren't redrawn when nothing changed; when hidden, the widget stops UI updates and animation but keeps fetching, and shows the latest snapshot as soon as it's restored. Tray and exit signals are event-driven rather than polled every second.

The visual design follows [apple-design-skill](https://github.com/naplesblue/apple-design-skill): a grey-white ground, white panels with hairline dividers, grayscale hierarchy with a single blue accent, and glass only on navigation, dialogs and the floating widget.

The desktop app builds with the .NET Framework that ships with Windows, so no extra runtime is needed. The launcher reuses the existing build and doesn't check sources or recompile. After changing the source, quit the widget from its menu, run `powershell -ExecutionPolicy Bypass -File desktop/build.ps1`, then start it again. The content fingerprinting, staging builds and ordered replacement in `desktop/build-support.ps1` remain for development and regression tests. Startup diagnostics go to `.data/widget-startup.log` and errors to `.data/widget-error.log`.

## macOS desktop widget

The Mac widget is a native app (Swift, with AppKit and SwiftUI) in `macos/`. It has everything the Windows widget has, described above: the strip, the nested rings and the click that switches their middles, the pets and their moods, the pace ticks, the hover cards with forecasts, the tooltips, the pin, the language button and the ⋯ menu. It docks as a column against the left or right edge of the screen and remembers its screen, position and layout. The rules behind the rings, cards, forecasts and placement are ported one to one from the Windows widget and tested against the same cases. Where macOS has its own way of doing things, the widget follows it:
- **Menu bar instead of tray:** a ring icon in the menu bar carries the tray's menu: show or hide the widget, reset its position, open the dashboard or the usage pages, switch language, or quit. The app has no Dock icon and never takes focus from the app you're using.
- **Glass:** macOS's own blur of whatever is behind the widget, with the same tint, grain, gloss and edges on top. It follows the Mac's light or dark appearance and turns solid with *Reduce transparency* or *Increase contrast*. With *Reduce motion* on, the pets and rings stop animating.
- **Type and language:** text is set in the system font. The language follows the first language in *System Settings → General → Language & Region* until you pick one with the EN / 中 button or from the menu-bar icon.
- **Spaces:** the widget shows on every desktop (Space), not only the one it was opened on.

Building needs Apple's command line tools with Swift 5.9 or newer, which `xcode-select --install` provides on macOS 13.5 or later; the full Xcode app isn't needed. `sh macos/build.sh` builds a release copy into `macos/bin/Agent Meter.app`, quitting a running copy first, and signs it ad hoc. That signature is only good for the Mac that built it, so build it on the Mac where you'll use it. The app finds the project three folders above itself, so leave it in `macos/bin`, or start it with `--root <project folder>`. To start it when you log in, add it under *System Settings → General → Login Items*. When the local service is offline it restarts it with `start.sh`, at most once a minute. An app opened from Finder gets only a minimal `PATH`, so `start.sh` looks for Node.js where Homebrew, MacPorts, Volta and nvm put it, then asks your login shell, which covers fnm, asdf, mise and the like.

**Status:** every push builds and tests the app on GitHub's macOS runners. The run renders the strip, the column and the cards in both themes and both languages, then drives a real window with the mouse: resting on the glass shows its tooltip, hovering a ring opens the card, clicking a ring switches the middles, dragging to the screen's edge docks it as a column, and the ⋯ menu opens. It also opens the app with the minimal environment Finder gives apps and checks that it starts the local service by itself. Those runners have the newest macOS (26 at the moment) on Apple silicon and build with the current Swift. Older macOS versions, Intel Macs and builds with Swift 5.9 haven't been tested, and the widget hasn't been used day to day on a Mac yet, so please open an issue if something looks or behaves differently from the Windows widget.

## Claude account quota

### Desktop account connection

This applies to the Node backend, the default. The Rust preview doesn't read the Claude desktop app's credentials.

The desktop account channel is off by default. It works on Windows and macOS. It reads the current user's encrypted Claude OAuth cache in memory only, matches the current account and its single organization, and sends a GET to the fixed address `https://api.anthropic.com/api/oauth/usage`. This quota is shared by the desktop app, web and CLI of the same account; it doesn't depend on status-line callbacks and makes no model requests.

Once you explicitly allow the connection, run `node scripts/connect-claude-desktop.mjs --enable` and restart the HUD service. Turn it off with `--disable` on the same command. The switch is stored in this project's `.data/claude-desktop-connection.json`; while it's absent, no credentials are read and no Claude quota is requested.

It normally queries every 5 minutes and waits at least 15 minutes when rate limited. HUD doesn't store access tokens, log raw responses, change Claude's configuration, or refresh or rotate tokens; when the connection expires, open Claude so the app renews it. If the organization can't be determined among several, it stops reading rather than show another account's quota. Offline values are marked as snapshots, and old values are cleared on sign-out or when the account connection becomes invalid.

Works with the standalone and Microsoft Store Claude data folders on Windows, including the `%LOCALAPPDATA%\Claude-Data` folder that newer Claude versions move them to (checked first). It relies on the desktop app's internal interface, not a third-party API the vendor promises to keep stable, so app updates may require adjustments. Verified with a real account on the Microsoft Store desktop app: it returns the 5-hour and 7-day quotas and their reset times.

On a Mac it reads the same cache from `~/Library/Application Support/Claude`. A `Claude-Data` folder there is checked first, in case newer versions move it as they did on Windows. Claude encrypts the cache with a key it keeps in your login Keychain as *Claude Safe Storage*, and the service reads that key with Apple's `security` tool. The first time, macOS asks whether `security` may use it:
- *Allow* answers for this run. The service keeps the key in memory only, so macOS asks again the next time the service starts.
- *Always Allow* stops the question, but from then on any program running under your account can read that key through `security` without being asked.
- *Deny* leaves Claude's quota out and isn't asked again until the service restarts.

The Mac path is covered by tests with synthetic data but hasn't been tried with a real Claude install yet.

Node.js 24.5+ is recommended on Windows; HUD uses both Node's default certificates and the Windows trusted certificate store, keeping full HTTPS validation.

### Terminal status-line bridge

Run `node scripts/connect-claude.mjs` to hook into the official status line. The script backs up `~/.claude/settings.json` and only adds `statusLine`; if you already have a custom status line it stops instead of overwriting it. Use `CLAUDE_CONFIG_DIR` to point at another Claude config folder.

This bridge is for the **Claude Code CLI in a terminal**. After you reopen the CLI, ordinary model responses trigger the status line and HUD reads the platform quota from it, with no extra requests made for HUD. Whether the fields appear depends on your Claude Code version and account type; when they're missing the state stays unknown rather than being estimated from tokens.

The terminal bridge is never invoked by Claude desktop sessions on this machine, so installing it doesn't connect the desktop quota; use the account connection above for that. HUD keeps a link to the [Claude usage page](https://claude.ai/settings/usage), and token records from desktop sessions are still counted.

The bridge only writes the session ID, quota windows, context values and collection time into this project's `.data`. It never stores the full stdin, prompts or credentials. To uninstall: `node scripts/connect-claude.mjs --remove`, which leaves the rest of your configuration untouched.

If you already have a status line, pipe the same stdin JSON to `scripts/claude-statusline.mjs` from your own status-line script and ignore its stdout to keep your existing display.

Reference: [Claude Code status line documentation](https://code.claude.com/docs/en/statusline).

## Settings

Agent Meter has no settings file. These environment variables change its defaults; set them before starting the service, for example `PORT=4320 ./start.sh` on a Mac, or `$env:PORT = 4320` in PowerShell before running `start.ps1`.

| Variable | Default | What it changes |
| --- | --- | --- |
| `PORT` | `4318` | The service's port. |
| `CODEX_HOME` | `~/.codex` | Codex's folder; sessions are read from `sessions` inside it. |
| `CODEX_BINARY` | found automatically | The Codex executable used to read the official quota. |
| `AGENT_HUD_DISABLE_RPC` | not set | `1` uses only the quota snapshots in Codex's logs. |
| `CLAUDE_CONFIG_DIR` | `~/.claude` | Claude Code's folder: sessions are read from `projects` inside it, and the status-line bridge edits its `settings.json`. |
| `NODE` | found automatically | The Node.js binary `start.sh` runs the service with. |
| `AGENT_METER_BACKEND` | `node` | `rust` runs the [Rust backend preview](#rust-backend-preview) instead, once it's built. |
| `AGENT_HUD_DATA_DIR` | `.data` in the project | Mainly for tests: where the service and the status-line script keep their data. Both must see the same value, and the widgets keep using `.data`. |

The widgets look for the service at `http://127.0.0.1:4318`. To use another port, start a widget with the service's address, and it will start the service on that port too:
- Windows: `desktop\bin\AgentHUD.exe "<project folder>" http://127.0.0.1:4320`
- macOS: `open "macos/bin/Agent Meter.app" --args --url http://127.0.0.1:4320`

## Troubleshooting

- **The service doesn't start:** the start scripts write its output to `.data/server.log` and its errors to `.data/server-error.log`. Check that `node --version` shows 22 or newer and that nothing else is using port 4318 (or set `PORT`).
- **The widget stays offline:** run the start script yourself to see why the service doesn't start. The first launch of a freshly built Windows widget can be held by antivirus for tens of seconds; its own logs are `.data/widget-startup.log` and `.data/widget-error.log`.
- **The dashboard is empty:** it counts only sessions on this machine, in `~/.codex/sessions` and `~/.claude/projects` (see `CODEX_HOME` and `CLAUDE_CONFIG_DIR`).
- **No Codex quota:** the service needs the Codex executable and a signed-in Codex. Until then it shows the latest snapshot from your sessions, labelled with its time.
- **No Claude quota:** connect it in one of the two ways under [Claude account quota](#claude-account-quota).

## Privacy and implementation

The service binds to 127.0.0.1 only and rejects cross-origin requests and unknown hosts. The browser receives session titles, short project names, models and usage — never raw conversations, tool output, file paths or login information. Parsing keeps only counts and metadata, and session files are opened read-only. `.data` is git-ignored.

The frontend fetches a snapshot every 5 seconds; the backend incrementally scans new log lines and tolerates half-written JSON. Codex's official quota is queried about once a minute and Claude's desktop quota normally about every 5 minutes. Missing, stale and disconnected data each have their own state.

Other platforms can be added as adapters in `lib/collector.mjs`, reusing the common session / request / quota structures in `lib/metrics.mjs`. Only Codex and Claude Code are actually connected today; no simulated platforms are shown.

## Tests

`npm test` or `node --test test/*.test.mjs`. Covers cache accounting, reasoning not double-counted, streamed-response deduplication, inherited-record exclusion, empty quotas, reset times and incremental reads.

Windows desktop regression: `powershell -ExecutionPolicy Bypass -File desktop/test.ps1`. It briefly shows separate test windows and uses its own state under `.data/desktop-tests`, without touching your real widget's position or settings. Covers the ring's text, every pet mood, the hover card, docking to a side of the screen and back, always-on-top recovery, pin-click toggling, the ⋯ menu and its placement, the language button, not stealing focus, tray show and exit signals, update and reset-time display, positioning across monitor gaps / negative coordinates / unplugged screens / scaling, correcting real out-of-bounds windows, no rendering while hidden, and no redraw of unchanged rings. Real multi-monitor hot-plugging and dragging between monitors with different DPI still need checking on matching hardware.

Update regression: `powershell -ExecutionPolicy Bypass -File desktop/test-launcher.ps1`, using a temporary project and background test processes. Covers first build, skipping unchanged sources, content checks when timestamps don't change, ordered replacement, and keeping the old process and binary when compilation fails; compatible with Windows PowerShell 5.1.

macOS: `swift test --package-path macos` runs the tests for the widget's shared rules: rings, the 5-hour/7-day switch, weekly blocks, forecasts, pet moods, cards and placement. The CI workflow in `.github/workflows/ci.yml` also runs `npm test` on Windows, macOS and Linux, and on macOS builds the app, renders its previews and drives a real window (see [macOS desktop widget](#macos-desktop-widget)).

## License

Released under the MIT License — see [LICENSE](LICENSE). The Codex and Claude marks in the widget and dashboard come from [LobeHub Icons](https://github.com/lobehub/lobe-icons) (MIT); they are trademarks of OpenAI and Anthropic and are not licensed under this project's MIT License.
