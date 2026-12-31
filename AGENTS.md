# Guide for agents

## Two repositories

Pinokio is made of two repositories. They normally lie next to each other in the same parent folder:

| Folder | What it is |
| --- | --- |
| `pinokio` (this one) | The desktop app: the Electron window, the splash screen, the installer and the updater. |
| `../pinokiod` | The server and all pages that the window shows. |

**Look in `../pinokiod` first.** Almost every feature is there, also when it looks like a change of the frontend:

| Folder in `../pinokiod` | What it has |
| --- | --- |
| `server/index.js`, `server/routes/` | The addresses the server answers |
| `server/lib/` | The logic behind them: projects, workspaces, people, access, terminal sessions |
| `server/views/` | The pages (EJS) |
| `server/public/` | The scripts and styles of the pages |
| `kernel/` | Shells, scripts, and the tools Pinokio installs |
| `test/` | The tests: `node --test test/<name>.test.js` |

If `../pinokiod` is not there, ask where it is. Do not edit `node_modules/pinokiod`: it is a copy.

**Before you change a page, read "Interface rules" in `../pinokiod/AGENTS.md`.**

`docs/developer-platform.md` describes projects, workspaces, people, terminals and the AI Agent.

## Git

These rules are for both repositories.

- Work on `develop`. Do not create a branch, also not for a large change.
- Commit every finished change to `develop` and push it: `git push origin develop`.
- Do not leave finished work uncommitted. Nobody sees it: the app is built from commits only.
- Look at `git status` in both repositories before you start. Another session can have changes there. Do not overwrite them.
- Do not push to `main`. A push to `main` of `pinokio` starts a release.

## A commit is a release

On the computer that runs Pinokio for other people, new commits on `develop` are built and started without a further question. So test before you commit. The restart waits while a program runs in a terminal of Pinokio.

## Name the session

The list of sessions in Pinokio shows the title of each session. When the first message of a session is a command or a plugin, such as `/caveman`, the title is only that word, and all these sessions look the same.

- In Claude Code a hook names the session by itself. It uses the subject of the newest commit of the session, for example "Open dialogs without a grey background". Do not tell the user to type `/rename`.
- So write each commit subject as a short title in plain words, about the work and not about the tool.
- The hook is in `.claude/session-title/` of the computer that runs the agents. It is not in git. Other agents use their own way to set the title at the end of the session.
