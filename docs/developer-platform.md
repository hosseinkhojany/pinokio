# Developer platform: architecture and decisions

This fork grows Pinokio into a self-hosted developer platform, one step at a time. Phase 1 adds **Projects**: open a local folder or clone a Git repository, without turning it into a Pinokio app.

## Two repositories

| Repository | Holds |
|---|---|
| `pinokio` (this one) | The Electron shell. It starts `pinokiod` and shows `http://localhost:42000`. |
| `pinokiod` | Everything else: pages, server, scripts, Git, terminals, Home Server, Remote. |

**Not done yet:** `package.json` must pin one commit of `hosseinkhojany/pinokiod`. It still says `^8.4.1`, which installs upstream's newest release from npm, without this fork's features. Push pinokiod first, then set the pin here. Do the same after each later change to pinokiod.

Work on pinokiod needs Node 22. One of its native packages (`node-pty`) has no ready-made build for Node 26.

On Windows, `npm install` in this repository builds native packages. It needs Visual Studio with C++ tools **and** the "Spectre-mitigated libs" component; without that component it stops with `MSB8040`.

## Running the pinokiod tests

Run the project tests from the pinokiod folder: `node --test test/projects.test.js test/projects-page.test.js`

**Before you run the whole suite, point `TEMP` and `TMP` at a folder you can empty afterwards.** On Windows, `test/vault-engine.test.js` leaves about 5 GB behind on every run. A few runs can fill the disk, and Windows then deletes System Restore points.

On Windows about 60 upstream tests fail without any of this fork's changes, and some files never end by themselves. Use `--test-force-exit --test-timeout=60000`, and compare the failures with those of the unchanged code.

## Where things are in pinokiod

| Area | Where |
|---|---|
| Server and most routes | `server/index.js` |
| Newer routes, one file each | `server/routes/*.js` |
| Script and shell execution | `server/socket.js`, `kernel/api`, `kernel/shell.js` |
| My Apps | Every folder in `<home>/api` |
| Settings kept outside the home | `kernel/store.js`, in `~/.pinokio/config.json` |
| Projects | `server/lib/projects.js`, `server/routes/projects.js`, `server/views/project*.ejs`, `server/public/projects.js` |

## Terms

- **Project:** a source folder. It is not an app and not a running process.
- **Launcher:** a Pinokio script that installs or runs something. A project may have one; it never needs one.
- **Workspace** (Phase 2): an environment in which someone works on a project. It should refer to a project by `id`.

## Decisions

1. **Only `id`, `path`, `name` and `added_at` are saved.** Branch, remote and project type are read from the folder on each view, so they cannot go stale. No remote address is saved, because it can hold a token.
2. **The list is in `~/.pinokio/config.json`,** so it survives a change of the Pinokio home.
3. **Adding or viewing a project never runs or changes anything in it.** This rules out the `git` program too: a repository's own `.git/config` can name a command that `git status` runs. Pages use `isomorphic-git`, which runs nothing.
4. **Clones go to `~/pinokio-projects` by default, not into the Pinokio home.** The server hands out the files of the home over HTTP.
5. **Clone runs `git` with an argument list, never through a shell.** Addresses with a password or token are refused, because they would show in the process list and stay in `.git/config`.
6. **A clone only deletes a folder it created itself.**
7. **Project routes answer only Pinokio's own pages,** reads included.
8. **Updates come from `hosseinkhojany/pinokio`.** With the upstream address, accepting an update would replace this fork with official Pinokio.

## Limits of Phase 1

- Private repositories over HTTPS work for GitHub only. Use SSH for others.
- An SSH host must already be known to the computer; otherwise the clone fails.
- The pages show no list of changed files (see decision 3).
- Network folders are refused, including WSL paths.
- If Pinokio quits during a clone, the unfinished folder stays and must be deleted by hand.

## Known security problems

These come from upstream and were found by reading the code. They are the next piece of work.

1. **Anyone who can reach the server can run commands on the host.** It listens on all network interfaces, has no login, allows every website (CORS `*`), and its websocket does not check where a request comes from. The checks on project routes do not change this.
2. **`/launcher/download` and `/checkpoints/install` put the Git address into a shell command.** The quoting does not stop `$(...)` in bash.
3. **`/openfs` puts a folder name into a shell command.**

Home Server, Remote and the `pterm` command line depend on today's access, so each needs a test before the first problem is fixed.

Pushing to `main` of this repository starts the release workflow.
