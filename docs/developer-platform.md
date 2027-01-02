# Developer platform: architecture and decisions

This fork grows Pinokio into a self-hosted developer platform, one step at a time. Phase 1 added **Projects**: open a local folder or clone a Git repository, without turning it into a Pinokio app. Phase 2 added **Workspaces**: work on several branches of a project at the same time. Phase 3 added **People**: give others access to chosen projects. Phase 4 added the **AI Agent**: work on a project with a coding agent in a page of Pinokio.

## Two repositories

| Repository | Holds |
|---|---|
| `pinokio` (this one) | The Electron shell. It starts `pinokiod` and shows `http://localhost:42000`. |
| `pinokiod` | Everything else: pages, server, scripts, Git, terminals, Home Server, Remote. |

**Not done yet:** `package.json` must pin one commit of `hosseinkhojany/pinokiod`. It still says `^8.4.1`, which installs upstream's newest release from npm, without this fork's features. Push pinokiod first, then set the pin here. Do the same after each later change to pinokiod.

Work on pinokiod needs Node 22. One of its native packages (`node-pty`) has no ready-made build for Node 26.

On Windows, `npm install` in this repository builds native packages. It needs Visual Studio with C++ tools **and** the "Spectre-mitigated libs" component; without that component it stops with `MSB8040`.

## Running the pinokiod tests

Run the tests of this fork from the pinokiod folder: `node --test test/projects.test.js test/projects-page.test.js test/workspaces.test.js test/people.test.js test/people-page.test.js test/given-apps.test.js test/access.test.js test/shell-injection.test.js test/agents.test.js test/shell-sessions.test.js test/agent-bar-shell-tabs.test.js test/terminal-session-titles.test.js test/idle-terminals.test.js test/telegram.test.js test/telegram-admin.test.js test/pipe.test.js`

**Before you run the whole suite, point `TEMP` and `TMP` at a folder you can empty afterwards.** On Windows, `test/vault-engine.test.js` leaves about 5 GB behind on every run. A few runs can fill the disk, and Windows then deletes System Restore points.

On Windows about 60 upstream tests fail without any of this fork's changes, and some files never end by themselves. Use `--test-force-exit --test-timeout=60000`, and compare the failures with those of the unchanged code.

## The running app follows `develop`

On the computer that hosts Pinokio, a Claude Code hook updates the running app after each reply, if there are new commits on `develop` in either repository. It builds a copy of the committed code, restarts the app, and puts the old version back if the new one does not answer.

- It lives in `.claude/`, which is not in Git: `settings.local.json` has the hook, `update-app/` the script and its log.
- The work runs as the Windows task "Pinokio update". It has no schedule. A task is needed because an app that is started over SSH does not appear on the desktop.
- Commits that only change `docs`, `.github` or the tests of pinokiod do not restart anything.
- Settings and the start screen show the build number beside the version, such as `8.4.1 build 2273`. It is the number of commits on `develop` in both repositories together, so it goes up with every change. The script writes it to `build.json`; an app that was built another way, or that runs from its code, has none.
- It does not install packages. After a change of dependencies, run `npm install` here first; the log says so.
- A restart ends everything that runs in Pinokio. So the new version waits until no program runs in a terminal, such as a coding agent, a server or a started workspace. An empty terminal does not count. The script finds these programs by the console of each terminal, not only by their parents: Git's bash runs a script, such as `npx`, in a way that loses its parent. It also waits while the AI Agent works. To restart at once, make the file `.claude/update-app/restart-now`.

## Where things are in pinokiod

| Area | Where |
|---|---|
| Server and most routes | `server/index.js` |
| Newer routes, one file each | `server/routes/*.js` |
| Script and shell execution | `server/socket.js`, `kernel/api`, `kernel/shell.js` |
| My Apps | Every folder in `<home>/api` |
| Settings kept outside the home | `kernel/store.js`, in `~/.pinokio/config.json` |
| Who may use the server | `server/lib/access.js` |
| People, roles and the log | `server/lib/people.js`, `server/routes/people.js`, `server/views/people.ejs`, `server/public/people.js` |
| AI Agent | `server/lib/agents.js` (sessions), `jcode.js`, `acp.js`, `process_job.js`, `server/scripts/jcode_gate.js`, `server/routes/agents.js`, `server/views/agent.ejs`, `server/public/agent.*` |
| Workspaces | `server/lib/workspaces.js`, and the same routes, page and script as projects |
| Terminals and their sessions | `server/public/shell-sessions.js` (the list), `agent-bar-panel.js` (the docked window and its tabs), `server/lib/terminal_session_helpers.js` (earlier sessions) |
| Projects | `server/lib/projects.js`, `server/routes/projects.js`, `server/views/project*.ejs`, `server/public/projects.js` |
| Telegram | `server/lib/telegram.js` (the bot), `server/lib/telegram_sessions.js` (what it says about sessions), `server/lib/telegram_admin.js` (what only the owner does: people, projects, logins), `server/routes/telegram.js`, `server/public/telegram-settings.js`, the Telegram section of `server/views/settings.ejs` |

## Terms

- **Project:** a source folder. It is not an app and not a running process.
- **Launcher:** a Pinokio script that installs or runs something. A project may have one; it never needs one.
- **Workspace:** an environment in which someone works on a project: a folder with its own branch, and what runs in it. It belongs to a project by `project_id`. The "workspaces" on Pinokio's Terminals page are something else: folders in the Pinokio home.

## Working in a project directly

A workspace is not needed to work on a project. The page of a project shows its terminals and, closed at first, its files, both for the folder of the project itself.

- In code this is the same as a workspace whose id is the id of the project: see `get()` in `server/lib/workspaces.js`. It is in no list and is never deleted.
- **The page has no start command and no list of workspaces** since 2026-12-31: the owner wanted the files there instead. The routes are still there, and the page of a workspace still opens by its address.
- The file editor is Pinokio's own (`server/routes/files.js`). It opens the folders of projects and workspaces, and refuses links that lead out of them. It cannot make new files; use a terminal for that.
- Several people share one folder and one branch. The last one to save a file wins.

## A project as an app

**Make an app** on the page of a project opens the Create app dialog, filled in with a request for a coding agent (`makeAppUrl()` in `server/lib/projects.js`). The user picks the agent there, and can change the request first. Nothing new is saved: the result is a normal app in My Apps.

- **On Telegram** it is `/make_app`, for the owner and admins too. See "Telegram" below.
- **The launcher is in `<home>/api/<name>`, the code stays where it is.** Each `shell.run` has the absolute path of the project. Deleting the app keeps the project. When the folder of the project moves, the paths in the launcher have to be changed.
- **Your own devices** open the running app through Remote, and other people through Home Server or Remote, when the app was given to them on the People page. Both need the local variable `url`, which `start.js` sets.
- **A public link** is `PINOKIO_SHARE_CLOUDFLARE=true` in the settings of the app, with `PINOKIO_SHARE_PASSCODE`. Without a passcode the app is open to everyone who has the link. Guesses are not limited, so use a long one. The link is a new one at each start.
- A development server such as Vite refuses the host names of Remote and of the public link. The request asks for the production build for this reason.
- Only the owner and admins see the button, and only for the project itself, not for a workspace, because a workspace is deleted.

## Terminals and sessions

The page of a project lists its sessions. The same list is behind the clock button of a docked terminal window, and behind **Sessions** in the toolbar of a terminal that fills the page.

- **Running** has the terminals in the folder of the project or below it. The bar at the top counts them too ("3 running").
- **Previous** has earlier sessions of Claude, Codex and Gemini in this folder, also those that were not started in Pinokio. A click takes the session up again in a new terminal. A plain terminal that has ended is not listed: nothing of it is kept.
- **Tabs:** the terminals of a project share one docked window. **+** adds one. The x of a tab closes the tab and the terminal goes on; **Stop** ends it. The tabs come back after a change of page.
- **Idle terminals stop by themselves.** A terminal with no output for 30 minutes is stopped, as with **Stop**, when nothing is in it but the empty prompt, or a coding agent (Claude, Codex or Gemini: the name of its process). A coding agent that waits for input writes nothing, so it counts as idle, and what it started, such as its MCP servers, stops with it; the session stays on disk under Previous. A server or a build that is not below a coding agent keeps its terminal. Before a terminal that looks empty is stopped, the programs on its console are asked too: Git's bash runs a script, such as `npm`, in a way that loses its parent. Only terminals of a person count, not the shells that an app's script runs: those that have a `terminal_id`, and those that the pages and Telegram start with an id `shell/terminals-<agent>-<session>` or `shell/workspace-<project>-terminal`. It is checked every minute. The time is the setting `idle_minutes` of the store (30 when it is not set, 0 turns it off); the owner sets it on Telegram with `/idle_time 45`. It is `server/lib/idle_terminals.js`. Gemini runs as `node`, so it is not known as an agent yet.
- The names come from the files that the agents keep themselves, such as `~/.claude/projects`. Only the first and last 256 KB of a Claude transcript are read: all of them together can be gigabytes.
- A session that is still open in another program is also under Previous. Pinokio cannot see that it is open.
- Only the owner and admins see the list. A developer has **New terminal** there, without the sessions of others.

## How a workspace works

- **Folder:** `~/pinokio-workspaces/<project>/<branch>`, made with `git worktree`. It shares the history with the project, so a commit in one is visible in the other at once. Git allows each branch in one place at a time.
- **Start** runs one command that the user enters, such as `npm run dev`, as a shell of Pinokio. **Stop** ends everything that runs in the folder, terminals and agents too. **Restart** does both.
- **Status** is not saved. It is read from Pinokio's list of shells each time, so it is right after a crash or a restart of Pinokio. Nothing starts again by itself.
- **Delete** removes the folder and keeps the branch with its commits. It asks once more when files are not committed. Files that Git ignores, such as `.env`, go without a second question.

## Decisions

1. **Only `id`, `path`, `name` and `added_at` are saved.** Branch, remote and project type are read from the folder on each view, so they cannot go stale. No remote address is saved, because it can hold a token.
2. **The list is in `~/.pinokio/config.json`,** so it survives a change of the Pinokio home.
3. **Adding or viewing a project never runs or changes anything in it.** This rules out the `git` program too: a repository's own `.git/config` can name a command that `git status` runs. Pages use `isomorphic-git`, which runs nothing.
4. **Clones go to `~/pinokio-projects` by default, not into the Pinokio home.** The server hands out the files of the home over HTTP.
5. **Clone runs `git` with an argument list, never through a shell.** Addresses with a password or token are refused, because they would show in the process list and stay in `.git/config`.
6. **A clone only deletes a folder it created itself.**
7. **Project routes answer only Pinokio's own pages,** reads included. This is stricter than the guard, which also lets pages of local apps in.
8. **Updates come from `hosseinkhojany/pinokio`.** With the upstream address, accepting an update would replace this fork with official Pinokio.

9. **Everything runs on the host.** Workspaces keep work apart, they do not lock anyone out: every process can read every folder. The owner decided on 2026-12-30 not to build the container phase.
10. **Creating a workspace runs no hooks of the repository.** Git filters that the repository's own `.git/config` names, such as Git LFS, do run.
11. **Pinokio deletes only `<root>/<project>/<workspace>`,** whatever the saved list says.

## Limits of Phase 2

- A new workspace has only what is in Git: no `node_modules` and no `.env`. Install and copy them first.
- Two workspaces that start the same server need different ports.
- One start command for each workspace. Anything more runs in a terminal.
- Creating a workspace of a very large repository shows no progress and cannot be cancelled.
- Submodules are not checked out.

## Limits of Phase 1

- Private repositories over HTTPS work for GitHub only. Use SSH for others.
- An SSH host must already be known to the computer; otherwise the clone fails.
- The pages show no list of changed files (see decision 3).
- Network folders are refused, including WSL paths.
- If Pinokio quits during a clone, the unfinished folder stays and must be deleted by hand.

## AI Agent

**AI Agent** on the page of a project or workspace opens a conversation with a coding agent that works in that folder. It takes text, pictures and files. Old sessions stay in the list.

- **The agent is [jcode](https://github.com/1jehuang/jcode)** (MIT), version 1.12.0. Pinokio downloads it on first use, checks its checksum, and talks to it with ACP, an open protocol. `acp.js` knows nothing about jcode, so another agent can take its place.
- **All its data is in `~/.pinokio/agents`,** apart from a jcode the user may have: the program, its login, the conversations and the attached files.
- **It asks before it changes a file or runs a command.** jcode has no questions of its own, so Pinokio uses its `pre_tool` hook: `jcode_gate.js` asks Pinokio and refuses when anything goes wrong. In the composer the user can choose "Accept edits" or "Don't ask".
- **Each session has a jcode of its own,** in a Windows job object. Stop ends it with everything it started, because jcode itself does not end running commands. The next message starts it again where it was. A crash of Pinokio ends them too.
- **A repository can name programs that jcode starts with a session** (`.mcp.json`, `.jcode/mcp.json`, `.claude/mcp.json`). jcode has no switch against that, so the page shows them and asks for trust first, and again when they change.
- **Keys of other programs are not used.** Variables such as `ANTHROPIC_API_KEY` are not passed on. That also means commands of the agent do not see them.
- **Who can use it:** whoever has full access. Developers and viewers can't.

Before a new version of jcode goes in, run `node test/jcode-real.js` in pinokiod. It uses the real program with a scripted model, without cost.

Limits:
- 64-bit Windows only. `process_job.js` has nothing for macOS and Linux yet.
- **A question is not a sandbox.** An allowed command can do whatever the user of this computer can.
- One gap in the questions remains: if Windows can't start the gate at all, jcode goes on without asking. Pinokio only checks that Node.js is there when a session starts.
- Programs that the agent starts through WMI or as a scheduled task are not ended by Stop.
- One model provider at a time, for all sessions.

## Telegram

**Settings → Telegram** connects a Telegram bot. Pinokio then tells the owner there when a session is done or asks something, and the owner can answer there.

- **Setup:** make a bot with @BotFather, paste its token, then press **Open the bot** and Start. That sends `/start <code>`; the code is shown on the page, good for 10 minutes and used once. That private chat is the owner's. Besides it only the chats of invited people are heard; every other chat is not answered.
- **Other people:** under **Other people** in the same section, choose somebody from the People page and send them the link that it shows. The link works once, within 24 hours, and connects their own Telegram. The bot then does for them what their role allows: an admin can do all that the owner can; a developer sees and uses the terminals of the given projects and starts new ones there with /new; a viewer sees the output of the commands of the given projects, without keys. Only the owner and admins get the AI Agent, as on the pages. `people.socketRequest()` decides this for each message and button, so there is one set of rules.
- **Who is told what:** the owner hears about all sessions. The others hear about those they started, wrote to or watch on Telegram. In the messages to the owner, 👤 and a name after the session say which other person used it last on Telegram. There is no name when the owner used it last, or somebody on a page: keys from a page do not say whose they are. When several people get a question of the AI Agent, the first answer counts, and the message changes for all.
- **How it ends:** **Remove** in this section, or a new code or Remove on the People page. The bot stops answering that chat at once. The log on the People page names the person for what they start, ask or allow on Telegram.
- **AI Agent:** a question comes with Allow and Deny; "finished" with the last words of the agent; errors too. A reply to one of these messages is a new message to the session.
- **Terminals:** when a person typed, the output after the last key ran at least 2 seconds, and then stopped for 3 seconds, the last lines of the screen come with the keys 1, 2, 3, 4, ↑, ↓, Enter and Esc, and with **End session**. That button asks first, then ends the terminal with all that runs in it, as on its page. This covers both "done" and "asks", because a program such as Claude Code looks the same in both. A reply is typed into the terminal with Enter. Only a message that is nothing but `@name` is typed without Enter: Claude Code then shows the files that it finds, the stream shows them in the chat, ↓ marks one, Enter takes it, and the next message goes behind it. Enter without ↓ first sends the `@name` as it is. A terminal that a person used says when it ended. Terminals that only scripts used stay silent.
- **/sessions** lists the running terminals and open AI Agent sessions, each with **▶**, which resumes it in the chat: it is the active session there until **Stop watching**, **/unwatch**, or until another one is. What the user writes without a number or a reply goes to it: text, pictures, files, and commands that the bot does not know, such as `/clear`. The bot streams it: the screen of a terminal every 3 seconds, or the messages and tools of the agent. The stream message then loses its buttons and says that watching stopped.
- **/new** asks for a project, then starts Claude, Codex, Gemini, a plain terminal or an AI Agent session in its folder, and makes it the active one. A terminal gets the start command of Pinokio's terminal starters and the id of the project's own "New terminal", so the project's page lists it under Running and opens it. For the AI Agent, the next message is its first request. Workspaces are not offered, only the folder of the project.
- **/make_app** asks for a project and a coding agent (Claude, Codex or Gemini), makes the folder of the app with the same request as **Make an app** on the page of the project, and starts the agent on it in a terminal, which is the active session then (`makeApp()` in `server/index.js`). When the name is taken, a reply to the message gives another one. The agent works before anybody typed, so for this terminal the bot tells each time that it worked and then waits, not only after a key. Starting the finished app is not on Telegram yet.
- **/end_idle** ends the terminals that do nothing, after a question. Idle is a session that did nothing for 30 seconds (a constant in `telegram_sessions.js`; it does not depend on `/idle_time`, which is only the time of the automatic stop): a Claude Code session that says itself `status: "idle"` (waits for the next prompt) or `"waiting"` (a dialog is open) in `~/.claude/sessions/<pid>.json`, since `statusUpdatedAt` for 30 seconds (`"busy"` is never idle; it does not depend on the output of the terminal), or a terminal with only an empty prompt or another coding agent in it and no output for 30 seconds (the rule of `idle_terminals.js`). A server or a build is not idle, also when it is quiet. The bot lists the terminals first, then **End N** ends those that are still idle; the list is kept in memory, so a press after a restart only asks to send the command again. A person ends only the terminals that they may write to. It is written to the log of the People page.
- **/previous_sessions** asks for a project or an app of My Apps, then lists the earlier sessions of Claude, Codex and Gemini in its folder, for a project also those of its workspaces, 8 at a time, each with **▶ Resume**. A session that made an app with `/make_app` is under the app, not under the project. It is the same list as **Previous** on the pages, and like there only the owner and admins get it. Resume starts the terminal with the id that the page of that session has, so the page opens the same terminal. For Claude Code the chat so far comes first, as `chat.md` (`chatOf()` in `shell_agent_sessions.js`): what the person wrote and what Claude said, without thoughts and tools. A session that runs in a terminal of Pinokio already is not started again, it only becomes the active one.
- **Numbers:** each session the bot names gets a number, shown as `[1]`, `[2]` and so on, from 1 up. A number is never given to a second session. `1: commit and push` sends that text to session 1, also when another one is active, the same as a reply to one of its messages. A 👍 on the message says it went in; "Not sent: …" says why not.
- **Pictures and files:** a picture or a document, such as a `.md` file, goes to a session in the same ways as text: to the active one, as a reply to a message of a session, or with `1: text` as its caption. Without a text the session is told to see the attached files. An album goes as one message. The AI Agent gets them as attachments. For a terminal they are saved in `.pinokio-temp` of its folder, and their paths are typed after the text. That folder has a `.gitignore` of its own, so they are not committed. When no session is active, a file with no reply and no number goes nowhere, and the bot says how to choose a session.
- **The whole answer:** the screen of a terminal shows only the last lines. When a terminal that runs Claude Code waits, the bot sends the last answer, to read in the message itself with its headings, lists, tables and code, and as `answer.md` at the end of the same message. It is a rich message of Telegram (`sendRichMessage`, `server/lib/telegram_rich.js`), which has room for 32,768 characters and 500 blocks; of a longer answer it shows as much as fits, and the file has all of it. HTML, pictures and links that are not for the web are taken out of the answer, as Telegram would make buttons of this bot from them. When Telegram refuses the message, the file comes with the start of the answer as its caption, up to 1024 characters, and the log says why. The answer is read from `~/.claude/projects/<folder>/<sessionId>.jsonl` by `lastAnswer()` in `shell_agent_sessions.js`. Above it is the start of the question that it answers, up to 300 characters. When Claude Code is done (`status: "idle"`), only this message comes. When it asks something or still works, when there is no new answer, or when it can't be sent, the screen with its keys comes too. A question of Claude Code (`status: "waiting"`) has its own look, "❓ Your answer is needed" and a quote, so that it is not taken for the live screen (👁, a black box). The same answer is sent once. A reply to the message goes into the terminal. Claude Code only; Codex and Gemini keep the screen.
- **Owner only, from Telegram:** the owner of the bot (not an admin of the People list) also does what the pages People, Projects and Login do, in `telegram_admin.js`. `/people` lists the people; each has buttons for the role, the projects and apps they may use, their access code, a link that connects their own Telegram, a new code and Remove (it asks first). **Add person** asks for a name in a reply; the new person starts as a viewer without projects. `/clone URL [name]` clones into `~/pinokio-projects` and shows the progress with Cancel; `/open FOLDER` adds a folder, and `/open` alone shows the folders of the computer as buttons, from the home folder, to walk to one and open it (the list of the Projects page, `projects.browse()`); both commands offer to start a session in the project. `/login` shows GitHub and Hugging Face: the bot sends the code to type on their page and says when it is done. `/idle_time N` shows or sets the minutes after which idle terminals stop by themselves. The token of a login never goes into a message. Every action is in the log of the People page.
- **Kept in** `~/.pinokio/config.json`, key `telegram`: the token, the bot, the chat of the owner and the chats and open invitations of the others. The token never goes back to a page.
- **For features later:** the bot knows nothing about sessions. A feature adds `command()`, `button()`, `reply()` and `numbered()` handlers to it, as `telegram_sessions.js` does. Each handler gets the user, `{ chat, person }`, and has to check what that person may do; `person` is null for the owner.
- **Who can set it up:** whoever has full access. Developers and viewers can't. Whoever has the chat of the owner or of an admin can allow the agent's commands and type into all terminals. Roles do not isolate here either, see "People" below.

Limits:
- The link between a message and its session, the numbers of the sessions, and the code are only in memory. After a restart of Pinokio a reply to an older message finds nothing, and the numbers start at 1 again.
- One active session at a time for each person. After a restart of Pinokio none is.
- Files of up to 20 MB, which is the limit of Telegram for bots. Voice messages, videos and stickers are not taken. Files in `.pinokio-temp` stay until somebody deletes them.
- "Waits" is a guess from quiet output. A program that never stops drawing, such as a spinner, sends nothing.
- One program at a time can read a bot's messages. A second Pinokio with the same token shows an error in Settings.
- Not done: desktop notifications are not forwarded, the parts cannot be switched off one by one, and groups are not answered.

## Who may use the server

Every page and call of pinokiod can end in a command on the computer. One guard decides who gets in: `server/lib/access.js`. It runs before everything else, also for the websocket.

| Visitor | Access |
|---|---|
| A program on this computer (such as `pterm`), or a browser here on `localhost` | Yes |
| A device of the Tailscale user that owns the Remote device | Yes. Tailscale says who asks. |
| Any other device | Only while Home Server is on, or through Remote, and after it entered a code once |
| A page of another website, in any browser | No |

- **The code of the super admin** gives full access and is for the owner's own devices. It stays the same until the owner chooses another on the People page, which signs out the devices with the old one. It is kept in `~/.pinokio/config.json`, outside the Pinokio home, because the server hands out the files of the home. Never put a code in the source: the forks are public.
- **A link on another website** opens a question first, because some pages run a command as soon as they open (`/shell/x?message=...`). Exceptions are the start page, `/connect/` and plain install links, which ask by themselves.
- **pinokio.co** may make the four `/anywhere` calls that its Remote page needs, and nothing else.
- **Home Server tells the visitor's address through `X-Forwarded-For`.** Every proxy that Pinokio starts must add this header and `X-Pinokio-Router`. Without them a visitor would look like this computer.
- **Another Pinokio on the network speaks for itself only.** Upstream believed any address it claimed, so it could open ports and read files here.

### People

The **People** page lists who else may use Pinokio. Each person has a code of their own, a role, a list of projects and a list of apps from My Apps.

| Role | Can do |
|---|---|
| Super admin | Everything. Built in, cannot be removed. This is the owner. |
| Admin | Everything, also manage people, but not see or change the code of the super admin |
| Developer | In the given projects: edit files, start and stop commands, use terminals, and create and delete workspaces. Start, stop and open the given apps |
| Viewer | See the given projects, their workspaces and the output. Open the given apps while they run |

- **Closed by default.** For developers and viewers, `server/lib/people.js` names each address and websocket message that is open. Everything else is refused, also what Pinokio adds later. A test compares this with all routes of the server.
- **Their websocket messages are made anew** from the allowed parts, with the folder of the workspace. The page of a shell gets a fixed folder and command too.
- **Given apps** are on the first page of the person, below the projects (`server/public/given-apps.js`). Start and Stop do the same as those of the Remote page (`startGivenApp()` and `stopGivenApp()` in `server/index.js`). Open leads to the address that works on the device of the person, through Home Server or Remote. To let a developer edit the files of an app, open its folder as a project and give that.
- **A rule for Claude Code** is a plain text for a developer, such as "Change only .md files in docs/". It can have any length. Claude Code takes up to 10,000 characters of each hook, so a longer rule is given in parts, with a hook for each. It is set on the People page or, by the owner, with `/people` on Telegram, where a rule that is too long for one message (4096 characters) is sent as a .txt or .md file. Claude Code gets it with each message of that person, typed on a page or sent on Telegram (`server/lib/rules.js`). Each terminal of Pinokio has `PINOKIO_RULE_FILE`; whoever types there, decides what is in that file, so the owner in the same terminal is not held by it. A `UserPromptSubmit` hook in `~/.claude/settings.json` prints the file, and is there only while a developer has a rule. A change counts from the next message on. The rule asks the agent; it does not lock files, because the person still has a command line and the file editor. Codex, Gemini and sessions outside Pinokio do not get it.
- **Rights are read on each request.** A change or removal also cuts open connections at once. Commands that already run go on.
- **The log** at the end of the page says who signed in, changed people, or worked on projects and workspaces. It is `~/.pinokio/audit.log`.

**Roles do not isolate.** A developer's commands run as the user of this computer. They can read all files, including the codes in `~/.pinokio/config.json`, and call Pinokio from this computer, which has full access. So a developer must be trusted with everything; containers, which would change that, are not planned. A viewer runs nothing, so there the limits hold.

### What changes for users

- Without Home Server, other devices can no longer connect to port 42000.
- Each address needs the code once, so the `http://192...` address and the `https://pinokio...localhost` address each ask.
- Two computers with Home Server still find each other, but opening pages or searching apps on the other one from here is refused: Pinokio cannot send the code yet.
- Sharing Pinokio itself through Cloudflare or local sharing now asks for the code. Shared apps do not.

### Limits

- Home Server over `http://` is not encrypted. Someone who can read the network traffic can take the login.
- Apps that Pinokio runs are not covered. An app that listens on the network is open to the network. Giving an app to a person decides who sees, starts and stops it in Pinokio, not who can open its address.
- An app is given by the name of its folder. After a rename it has to be given again, and another app that gets the same name is given too.
- There is one group of people. Separate teams and a role for each project do not exist yet.
- Any program on this computer is trusted, and so is a web page that such a program serves on `localhost`.

Pushing to `main` of this repository starts the release workflow.
