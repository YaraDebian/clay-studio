# Clayday

**Your workday as a cosy air-dry clay studio.** Open it in the morning, sit down at the table and see where you stopped yesterday: Slack asks, meetings, Claude sessions, pull requests and ideas, all modelled by hand.

![Clayday in the morning: corkboard with sticky notes, meeting slabs, sleepy clay lumps and vases on the cutting mat, the drying rack, the sketch pad and the sketchbook](docs/studio-morning.jpg)

The screenshots in this file use sample data.

Clayday is a Claude artifact (a three.js scene in one HTML page) plus a small local helper that reads your Claude sessions, cmux tabs and GitHub. The light follows the real clock, from dawn to dusk.

## What is on the table

| Object | What it shows | What you can do |
| --- | --- | --- |
| **Corkboard** | Slack messages that need you: mentions, DMs and pings to your team group, as sticky notes. Unread emails from the last 3 days and your own notes go here too. | **Done** adds ✅ to the Slack message. **👀 On it** adds 👀 and keeps the note. **Discard** removes it for good. |
| **Sticky-note pad** | A pad beside the board. | Click it to pin a note to yourself. |
| **Work board** | Today's meetings as clay slabs, with a "now" flag. | Click a slab to join the call. |
| **Cutting mat** | Your Claude sessions as sleepy clay lumps, and your open PRs as unfinished vases. | **Open in cmux** jumps to the tab. **Done** closes the cmux tab. |
| **Sketch pad** | Your open PRs with "prototype" in the title, as a list of sketches. | Click a line to open it on GitHub. |
| **Drying rack** | Merged PRs that wait for the next production deploy, painted. Review requests for your team. | Click a piece to open it on GitHub. |
| **Market calendar** | The last production deploy and the next one ("market day"). | Links to your deploy dashboard, if you set one. |
| **Sketchbook** | Ideas you want to make, and the Claude artifacts you published from this computer. | Turn an idea into a Notion page or a Claude doc. Find and open an artifact. |
| **Sponge** | Things on your Mac that you no longer need. | Squeeze it to free RAM and disk (see below). |
| **Jar** | A clay pellet for each thing you finish today. | Click it to see the list and undo. |
| **Rolling pin** | | Roll it to refresh everything. |
| **Tea** | | Take a sip. |

Click an object to see its details and its actions:

![The details panel of a pull request with failing checks](docs/inspect-pr.png)

Prototype PRs stay off the mat and go on the sketch pad:

![The sketch pad with two prototype pull requests, next to the paint palette](docs/sketch-pad.jpg)

![The studio spirit's plan card](docs/plan-card.png)

A cheeky **studio spirit** writes the plan card at the top left. It reads what is still open and suggests up to three next moves. Items you mark Done never come back on a later day, and a Slack thread comes back only when someone writes in it again.

## The sponge

![The sponge panel](docs/sponge.png)

The sponge finds things that are safe to clean up, and shows each with its size:

- **Idle dev-pool slots** (if you set up a pool): services nobody uses (RAM), and the rebuildable folders inside a slot that no session or process is using (`node_modules`, `.pnpm-store`, `tmp`, `log`). It only deletes folders that git ignores, so your code, branches and uncommitted changes stay.
- **Worktrees** whose work is all pushed and clean, removed with `git worktree remove`. The branches stay on GitHub.
- **Worktrees with uncommitted changes or unpushed commits** (never ticked by default). The row says what you lose. If you tick one, `git worktree remove --force` deletes its uncommitted changes for good. The branch and its commits stay.
- **`node_modules`** in worktrees that you did not touch for 7 days (not ticked by default).
- **Docker**: stopped containers, unused images and build cache. Never volumes, so databases stay. It only appears when Docker is running.
- **Xcode simulators**: duplicates (it keeps the newest of each name) and unavailable ones, only when they are shut down.
- **pnpm**: old store versions that the current pnpm no longer uses, and `pnpm store prune` for packages no project uses.
- Records of worktrees whose folder is already gone.

Unless you tick it yourself, it never touches unpushed or uncommitted work. It never touches the main checkout, the pool slots themselves, or a folder that is open in cmux, used by a running process or used by a recent Claude session. It checks each item again just before it cleans. The cleanup runs in the background and the panel shows its progress, so big deletions can take minutes.

Set `sponge.rebuildable` in your config to change which folder names count as rebuildable.

## How it works

```
studio.html   the artifact: scene, UI and data loading
server.mjs    stdio MCP server; it only loads tools.mjs again when that file changes
tools.mjs     the helper's tools: studio_config, my_artifacts, claude_sessions, github_prs, open_session,
              close_session, sponge_scan, sponge_wipe, sponge_status
video/        the showcase video (HyperFrames) and its capture rig
```

The page gets its data through artifact capabilities:

- **Google Calendar** for meetings, **Slack** for asks and reactions, **Gmail** for unread emails, **Notion** and **Claude Docs** for the sketchbook.
- **`host:clay-studio`** for your settings (`studio_config`) and local data: Claude sessions (desktop app records and CLI transcripts), cmux tabs (`~/Library/Application Support/cmux`), GitHub through `gh`, and the sponge.
- **`db`** to keep your progress, sticky notes and sketchbook. **`sample`** to sort Slack and write the plan card.

## Before you install

- **macOS only.** The helper uses macOS paths and tools (`lsof`, `open`, the Claude desktop app's folders).
- You need a recent Node (it is developed on Node 26), the [GitHub CLI](https://cli.github.com) signed in (`gh auth login`), and the Claude desktop app with Claude Code. cmux is optional.
- **The helper reads private data on your Mac:** your Claude Code transcripts and session records, your cmux tabs, and GitHub through your `gh` login. It talks to the Claude app over stdio only. It opens no network port and sends nothing anywhere by itself.
- **The sponge deletes for good.** Nothing goes to the Trash. Read each row before you squeeze. Docker cleanup runs `docker system prune -af`.
- **The helper loads `tools.mjs` again each time the file changes.** A `git pull` thus changes what runs on your Mac at once. Read the diff before you pull.
- This is a personal project. It has no tests and no warranty (see [LICENSE](LICENSE)).

## Set it up

1. Register the helper with Claude Code. Use the absolute path to your `node`, because the desktop app does not see your shell's `PATH`:

   ```bash
   claude mcp add -s user clay-studio -- "$(which node)" "$PWD/server.mjs"
   ```

2. Add the same server to the Claude desktop app's `claude_desktop_config.json` under `mcpServers`.
3. Quit the Claude app with ⌘Q and open it again.
4. Publish your own copy of the page. Open this folder in Claude Code and ask:

   > Publish `studio.html` as an artifact with these capabilities: `mcp` for Google Calendar (`list_events`), Slack (`slack_search_public_and_private`, `slack_add_reaction`), Gmail (`search_threads`), Notion (`notion-create-pages`), Claude Docs (`batch`) and `host:clay-studio` (all its tools), plus `db`, `user` and `sample`.

   If you use the optional `deploy` setting, also name that connector and its tool in the prompt.

5. Open your new artifact in the Claude app and allow the connectors when it asks. A connector that you do not have only leaves its part of the table empty.

Each person runs their own copy. An artifact is private to the person who published it, and it reads that person's own Slack, calendar and computer, so there is no shared page to request access to.

Edits to `tools.mjs` apply at once. You do not need to restart the app.

## Your settings

Personal and work settings never go in this repo. The helper reads them from `~/.config/clayday/config.json` (or the file in `CLAYDAY_CONFIG`). Copy [`config.example.json`](config.example.json) there and fill it in:

| Key | What it is for |
| --- | --- |
| `name`, `about` | The greeting, and a line about you for the studio spirit. |
| `slack.userId`, `slack.teamId`, `slack.teamHandle` | Your Slack mentions and your team group's pings. |
| `deployDashboardUrl` | The link on the market calendar. |
| `deploy` | Optional. A connector tool that reports which release serves traffic in each environment (`server`, `tool`, `service`, `envs`). A merged pull request then stays on the rack until every listed environment runs it. Without it, the newest production tag decides. The tool must take `env`, `service` and `last_hours`, and return rows with `service`, `version` (`release-<env>-<YYYYMMDD>t<HHMMSS>…`) and `status`. |
| `github.repo`, `github.reviewTeam`, `github.reviewBase` | Your PRs, deploy tags (`production-*`) and your team's review queue. Only PRs that target `reviewBase` (default `main`) show, so stacked PRs stay out. |
| `sponge.repos`, `sponge.pool`, `sponge.rebuildable` | Which repos the sponge checks for worktrees, and an optional pool of dev slots with `pool-status.sh` and `slot-stop.sh` scripts. |

`CLAY_GH` sets the path to `gh` if it is not in `/opt/homebrew/bin` or `/usr/local/bin`.

## The video

[`video/`](video) holds a 46-second showcase, "A morning at the table": one camera move across the studio from dawn to dusk.

![Clayday at dusk](docs/studio-dusk.jpg)

- `video/capture/capture.mjs` renders the real page with sample data (not real Slack or PRs) to 4K stills.
- `video/film/build.py` writes the HyperFrames scene: camera moves, cursor, captions and the real UI panels.
- `video/capture/music.py` makes the music bed with MusicGen on your Mac.

```bash
cd video/film
python3 build.py
npx hyperframes render -q delivery -o renders/clayday.mp4
```

## License

[MIT](LICENSE)
