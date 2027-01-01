<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="pictures/logoDark.svg">
    <img src="pictures/logoLight.svg" width="280" alt="Dember">
  </picture>
</p>

<p align="center">A small ember on your Mac that lights up when your coding agents need you.<br>Watches <a href="https://omp.sh">omp</a>, <a href="https://code.claude.com">Claude Code</a>, <a href="https://openai.com/codex">Codex</a>, <a href="https://opencode.ai">OpenCode</a>, Copilot CLI, Antigravity CLI and Grok Build, and the chats of the browser <a href="https://aside.com">Aside</a> if you switch that on.<br><a href="#does-it-work-with-my-setup">See whether it works with your setup</a></p>

<p align="center">
  <a href="https://github.com/dember-app/dember/releases/latest/download/Dember.dmg"><img src="pictures/downloadEnglish.svg" height="52" alt="Download for Mac"></a>
</p>

<p align="center">
  <a href="https://github.com/dember-app/dember/releases/latest"><img src="https://img.shields.io/github/v/release/dember-app/dember?label=version&color=FF8F1F&labelColor=241812" alt="Newest version"></a>
  <img src="https://img.shields.io/badge/macOS-26_or_later-FF8F1F?labelColor=241812" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/Apple_silicon-M1_or_later-FF8F1F?labelColor=241812" alt="Apple silicon, M1 or later">
</p>

<p align="center">English · <a href="README.ko.md">한국어</a> · <a href="https://dember.app/">dember.app</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="pictures/demoEnglish.png">
    <img src="pictures/demoEnglish.webp" width="800" alt="Demo: several agents work at once and one of them waits for an answer. Dember lights up and shows the question, and two clicks answer it. A click on Dember opens the list of all sessions. A small ember drifts off when a server is lost. Called with the keyboard, Dember flies to the pointer.">
  </picture>
</p>

## Features

- **One look is enough**: one ember shows how all your sessions are doing.
- **Answer on the spot**: allow or deny a command or a change to your files, and the agent goes on. When a reply ends with a question, pick a ready answer (this needs [omp](https://omp.sh)).
- **All your work in one list**: the sessions that need you come first. One click brings the tab or the app of a session to the front.
- **Your servers, too**: over SSH, their sessions appear next to the ones on your Mac.
- **Comes when you call**: press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> and it flies to your pointer, by another way each time. It likes being petted, too.
- **Token use**: by day, by model and by machine.

## Does it work with my setup?

As of Dember 0.1.14. The app runs on a Mac with Apple silicon (M1 or later) and macOS 26 or later. It does not run on Intel Macs, Windows or Linux. Sessions on a Linux server can be [watched from the Mac over SSH](#servers-over-ssh).

| Mark | Meaning |
|---|---|
| ✅ | Works at once |
| 🔌 | Works once you have connected the tool, or switched Aside on: on the page of the first start, or in **Settings › Connections › Agent Tools**. Editors only there. A connected tool works in the sessions that you open from then on |
| ➕ omp | Also needs [omp](https://omp.sh), a coding agent for the terminal, logged in to Claude, on this Mac: the end of the reply goes to Claude through it, which prepares the answers. **Reading Replies** has to be on for the tool |
| ➖ | Not from Dember. You do it in the window of the tool |
| 🧪 | Built, but not tried with the real app yet |

### Agents

| Your tool | See and be told | Allow and choose | Ready answers | End | Tried with |
|---|---|---|---|---|---|
| **omp** | ✅ | 🔌 allow or deny only | 🔌➕ omp | ✅ | 19.9.1 |
| **Claude Code** | ✅ | 🔌 | 🔌➕ omp | ✅ | 2.1.358 |
| **Codex CLI** | ✅ | ✅ | ➕ omp | ➖ | 0.180.0 |
| **OpenCode 2** | ✅ | ✅ | ➕ omp | ➖ | 2.7.0 |
| **OpenCode 1** | ✅ | ➖ | ➖ | ➖ | 1.19.6 |
| **Copilot CLI** | ✅ | ➖ | ➖ | ✅ | 1.0.129 |
| **Antigravity CLI** | ✅ | ➖ | ➖ | ✅ | 1.6.5 |
| **Grok Build CLI** | ✅ (permission alerts: 🔌) | ➖ | ➖ | ✅ | 2.0.31 |
| Code tab of the Claude app | ✅ | 🔌 | 🔌➕ omp | ➖ | 20.10192.1 |
| Claude chat in VS Code | ✅ | 🔌 | 🔌➕ omp | ➖ | 2.1.358 |
| Codex app (inside the ChatGPT app) | ✅ (permission alerts: usually after about 35 seconds, for MCP tools not always) | ➖ | ➖ | ➖ | 26.1218.102019 |
| Codex chat in VS Code 🧪 | ✅ (permission alerts: usually after about 35 seconds, for MCP tools not always) | ➖ | ➖ | ➖ | |
| Chats of the browser **Aside** | 🔌 once switched on (permission alerts not tried yet) | ➖ | ➖ | ➖ (archive instead) | 2.26.1229.110 |

- **Allow and choose**: the agent asks whether it may run a command or change files, or gives you choices, and you click in Dember. **Ready answers**: a reply ends with a question, and Dember has two answers ready. To write an answer of your own, go to the window of the tool.
- **Without omp** there are no ready answers, and Dember tells you that a reply has come but not whether it is a question or a report. Everything else works as the table says.
- **With omp**, ready answers also need **Reading Replies** switched on for the tool, which lets Claude read how a reply ends: Dember asks about omp at the first start, and the others are switched on in the settings. To omp in the terminal app [Orca](https://orca.dev), Dember can send ready answers without connecting.
- **Claude Code** 2.1.212 or later can be watched and ended. To connect it, you need 2.1.333 or later. To allow and answer in the Claude app and in the Claude chat of VS Code, connect **Claude Code**.
- **Codex CLI** started with `--no-daemon`, `--profile`, `--strict-config` or a setting changed by `-c` has no buttons in Dember, and its alerts may come late. There are no buttons for the use of an MCP tool, either. Allow these in the window of Codex.
- **OpenCode** 1 or 2? Run `opencode --version`. 1.x is OpenCode 1. Of 2.x, Dember needs 2.3 or later.
- **Grok Build CLI** has to be 2.0 or later. Run `grok --version`. Sessions of 1.x do not show.
- **Copilot CLI, Antigravity CLI, Grok Build CLI** can be ended when their window holds only one session.
- **Aside** comes on top of the agents above and is off at first. Switch it on in **Settings › Connections › Agent Tools**. It needs the Aside CLI. Dember shows only the chats that are at work, that wait for you, or whose reply or error you have not seen yet. You answer in Aside.
- **Tried with** is the version that was tried with a real account and model. Other versions may behave differently. When Dember cannot read a version, the settings say so.
- **Not yet**: the ordinary chats of the Claude app and the ChatGPT app, the AI of browsers other than Aside, Copilot chat in VS Code, Cursor’s own agent (Cursor CLI), Gemini CLI, Gemini Code Assist, the AI of JetBrains, Pi.

### Terminals and editors

What you can do with a session is in the table above and, on this Mac, does not depend on your terminal. The terminal only decides what comes to the front when you click **Open session**.

| Your app | What comes to the front |
|---|---|
| **Orca**, **tmux** | ✅ The tab |
| **iTerm**, macOS **Terminal** | ✅ The tab |
| **Ghostty** | ✅ The tab. Before 1.4.0, the window |
| **Warp** | ✅ The tab |
| **VS Code** | 🔌 The terminal tab or the Claude chat. Not connected: the window |
| **Cursor** (now the Grok Build editor), **Windsurf** (now Devin), VSCodium, Kiro 🧪 | 🔌 Same as VS Code. In the settings, use the button of **VS Code** |
| Any other app: JetBrains, Zed, kitty, WezTerm and so on | The window |
| Inside **screen** or **zellij** | ➖ Nothing comes to the front |

### Servers over SSH

A Linux server needs Python 3.9 or later and a login with your SSH key, without a password. Dember is not installed there: the programs that read the sessions are sent at each connection, and nothing stays on its disk.

| Your tool on the server | See and be told | Allow and choose | Ready answers | End |
|---|---|---|---|---|
| **omp** | ✅ | ➖ | ➕ omp, only for sessions in Orca | ✅ |
| **Claude Code** | ✅ | ➖ | ➖ | ✅ |
| **Codex CLI**, **OpenCode 2** 🧪 | ✅ | ✅ | ➕ omp | ➖ |
| OpenCode 1 🧪 | ✅ | ➖ | ➖ | ➖ |
| Copilot CLI, Antigravity CLI, Grok Build CLI 🧪 | ✅ (Grok Build: no permission alerts) | ➖ | ➖ | ✅ |

**Open session** shows a session that runs on a server when it is in Orca, or in a tab of this Mac that is logged in there directly with `ssh`. One that has ended goes on in a new tab of your Mac, over SSH.

## Install

Open [Dember.dmg](https://github.com/dember-app/dember/releases/latest/download/Dember.dmg) and drag Dember into your Applications folder.

**macOS blocks Dember the first time**, because it has no signature of Apple yet. To allow it:

1. Open Dember and click **Done**, not **Move to Trash**.
2. Go to **System Settings › Privacy & Security**, scroll down and click **Open Anyway**.
3. Confirm once more.

| | You need | What for |
|---|---|---|
| **Required** | macOS 26 or later, Apple silicon | |
| | At least one of [omp](https://omp.sh), [Claude Code](https://code.claude.com), [Codex](https://openai.com/codex), [OpenCode](https://opencode.ai), Copilot CLI, Antigravity CLI and Grok Build, on this Mac or on a server | The agents that Dember watches |
| | Apple’s Command Line Tools | Reading the sessions. Install: `xcode-select --install` |
| **Optional** | omp, logged in to Claude | Telling questions from reports, and ready answers |
| | [Orca](https://orca.dev) | Answering omp on a server from Dember |

At the first start a page shows what is missing, and the sessions that run show up by themselves. To allow commands of omp and Claude Code from here, click **Connect** on that page and open a new session.

## Usage

| | |
|---|---|
| Click | See all the work |
| Drag | Move it |
| Scroll | Make it bigger or smaller |
| Right-click | Hide it (the icon in the menu bar brings it back), keep it quiet, change its look, open the settings, quit |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> | Call it to the pointer, send it back |

The [guide](docs/guide.md) tells you what the faces mean, how to add a server, and what to do when something is wrong.

## FAQ

**Does it work with Claude Code or Codex?**<br>
Yes. You see what every session is doing and are told when one needs you. You can allow and choose in Codex CLI at once, and in Claude Code once you have connected it in the settings. On a server, Claude Code can only be watched and ended. The Codex app can only be watched. The [tables above](#does-it-work-with-my-setup) have the other tools and the terminals.

**Does my work leave my Mac?**<br>
No reply of an agent goes to a model before you agree. With **Reading Replies** on, the end of a finished omp reply goes to Anthropic’s Claude, through your own omp login. That is how Dember tells a question from a report and prepares answers. Each reply uses a little of your limits or your API bill. If you have omp, Dember asks at the first start, and you can change it in the settings at any time. For the other tools, for servers that you add, and for replies written by other makers’ models it is off at first. That is not the whole list: requests for limits, prices and new versions go out without asking you, with none of your work in them, and a server that you choose gets the programs that watch it, the words by which you hide work, and your answers. Dember itself has no server and collects nothing. [Privacy](docs/privacy.md) has all of it, and how to stop each of them.

**How do I update or remove it?**<br>
Dember tells you once when there is a new version, and the top of its settings says it, too. Quit Dember, download it again and replace the old one. Your settings stay. macOS blocks each new version once, too: [allow it](#install) as you did the first time. It may also ask again whether Dember may control your terminal. To remove Dember, click **Disconnect** for every tool in **Settings › Connections › Agent Tools** **before** you put the app in the Trash. The [guide](docs/guide.md#remove-dember) has the other steps.

## Feedback

Found a bug, or have an idea or a question? [Open an issue](https://github.com/dember-app/dember/issues/new/choose), in English or Korean. Report security problems to [security@dember.app](mailto:security@dember.app).

<sub>The source code is not public.</sub>
