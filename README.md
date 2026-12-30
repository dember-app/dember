<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="pictures/logoDark.svg">
    <img src="pictures/logoLight.svg" width="280" alt="Dember">
  </picture>
</p>

<p align="center">A small ember on your Mac that lights up when your coding agents need you.<br>Watches <a href="https://omp.sh">omp</a>, <a href="https://code.claude.com">Claude Code</a>, <a href="https://openai.com/codex">Codex</a>, <a href="https://opencode.ai">OpenCode</a>, Copilot CLI, Antigravity CLI and Grok Build.<br><a href="#does-it-work-with-my-setup">See whether it works with your setup</a></p>

<p align="center">
  <a href="https://github.com/dember-app/dember/releases/latest/download/Dember.dmg"><img src="pictures/downloadEnglish.svg" height="52" alt="Download for Mac"></a>
</p>

<p align="center">
  <a href="https://github.com/dember-app/dember/releases/latest"><img src="https://img.shields.io/github/v/release/dember-app/dember?label=version&color=FF8F1F&labelColor=241812" alt="Newest version"></a>
  <img src="https://img.shields.io/badge/macOS-26_or_later-FF8F1F?labelColor=241812" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/Apple_silicon-M1_or_later-FF8F1F?labelColor=241812" alt="Apple silicon, M1 or later">
</p>

<p align="center">English · <a href="README.ko.md">한국어</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="pictures/demoEnglish.png">
    <img src="pictures/demoEnglish.webp" width="800" alt="Demo: several agents work at once and one of them waits for an answer. Dember lights up and shows the question, and two clicks answer it. A click on Dember opens the list of all sessions. A small ember drifts off when a server is lost. Called with the keyboard, Dember flies to the pointer.">
  </picture>
</p>

## Features

- **One look is enough**: one ember shows how all your sessions are doing.
- **Answer on the spot**: allow a command or deny it, or pick a ready answer, and the agent goes on.
- **All your work in one list**: the sessions that need you come first. One click brings the tab or the app of a session to the front.
- **Your servers, too**: their sessions stand beside those of your Mac, over SSH.
- **Comes when you call**: press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> and it flies to your pointer, by another way each time. It likes being petted, too.
- **Token use**: by day, by model and by machine.

## Does it work with my setup?

As of Dember 0.1.6. The app runs on a Mac with Apple silicon (M1 or later) and macOS 26 or later. It does not run on Intel Macs, Windows or Linux. Sessions on a Linux server can be [watched from the Mac over SSH](#servers-over-ssh).

| Mark | Meaning |
|---|---|
| ✅ | Works at once |
| 🔌 | Works once you have connected the tool in Dember’s **Settings › Connections › Answer from here** |
| ➕ omp | Also needs omp, logged in to Claude, on this Mac: omp writes the ready answers |
| ➖ | Not from Dember. You do it in the window of the tool |
| 🧪 | Built, but not tried with the real app yet |

### Agents

| Your tool | See and be told | Allow and choose | Ready answers | End | Tried with |
|---|---|---|---|---|---|
| **omp** | ✅ | 🔌 allow or deny only | 🔌➕ omp | ✅ | 19.9.0 |
| **Claude Code** | ✅ | 🔌 | 🔌➕ omp | ✅ | 2.1.358 |
| **Codex CLI** | ✅ | ✅ | ➕ omp | ➖ | 0.180.0 |
| **OpenCode 2** | ✅ | ✅ | ➕ omp | ➖ | 2.7.0 |
| **OpenCode 1** | ✅ | ➖ | ➖ | ➖ | 1.19.6 |
| **Copilot CLI** | ✅ | ➖ | ➖ | ✅ | 1.0.129 |
| **Antigravity CLI** | ✅ | ➖ | ➖ | ✅ | 1.6.5 |
| **Grok Build CLI** | ✅ (permission alerts: 🔌) | ➖ | ➖ | ✅ | 2.0.31 |
| Code tab of the Claude app 🧪 | ✅ | 🔌 | 🔌➕ omp | ➖ | |
| Claude chat in VS Code 🧪 | ✅ | 🔌 | 🔌➕ omp | ➖ | |
| Codex app (inside of the ChatGPT app) 🧪 | ✅ (permission alerts: 35 seconds late) | ➖ | ➖ | ➖ | |
| Codex chat in VS Code 🧪 | ✅ (permission alerts: 35 seconds late) | ➖ | ➖ | ➖ | |

- **Allow and choose**: the agent asks whether it may run a command, or gives you choices, and you click in Dember. **Ready answers**: a reply ends with a question, and Dember has two answers ready. To write an answer of your own, go to the window of the tool.
- **Without omp** there are no ready answers, and Dember tells you that a reply has come but not whether it is a question or a report. Everything else works as the table says.
- **With omp**, ready answers for another tool also need **Reading Replies** switched on for that tool in the settings. To omp in Orca, Dember can send ready answers without connecting.
- **Claude Code** 2.1.212 or later can be watched and ended. To connect it, you need 2.1.333 or later. To allow and answer in the Claude app and in the Claude chat of VS Code, connect **Claude Code**.
- **OpenCode** 1 or 2? Run `opencode --version`. 1.x is OpenCode 1.
- **Copilot CLI, Antigravity CLI, Grok Build CLI** can be ended when their window holds only one session.
- **Tried with** is the version that was tested, with a test model instead of a real one.
- **Not yet**: the ordinary chats of the Claude app and the ChatGPT app, Copilot chat in VS Code, Cursor’s own agent (Cursor CLI), Gemini CLI, Gemini Code Assist, the AI of JetBrains, Pi.

### Terminals and editors

What you can do with a session is in the table above and does not depend on your terminal. The terminal only decides what comes to the front when you click **Open session**.

| Your app | What comes to the front |
|---|---|
| **Orca**, **tmux** | ✅ The tab |
| **iTerm**, **Terminal** of macOS 🧪 | ✅ The tab |
| **Ghostty** 🧪 | ✅ The tab. Before 1.4.0, the window |
| **Warp** 🧪 | ✅ The tab |
| **VS Code** 🧪 | 🔌 The terminal tab or the Claude chat. Not connected: the window |
| **Cursor** (now the Grok Build editor), **Windsurf** (now Devin), VSCodium, Kiro 🧪 | 🔌 Same as VS Code. In the settings, use the button of **VS Code** |
| Any other app: JetBrains, Zed, kitty, WezTerm and so on | The window |

### Servers over SSH

A Linux server needs Python 3.9 or later and a login with your SSH key, without a password. Dember is not installed there.

| Your tool on the server | See and be told | Allow and choose | Ready answers | End |
|---|---|---|---|---|
| **omp** | ✅ | ➖ | ➕ omp, only for sessions in Orca | ✅ |
| **Claude Code** | ✅ | ➖ | ➖ | ✅ |
| **Codex CLI**, **OpenCode 2** 🧪 | ✅ | ✅ | ➕ omp | ➖ |
| OpenCode 1 🧪 | ✅ | ➖ | ➖ | ➖ |
| Copilot CLI, Antigravity CLI, Grok Build CLI 🧪 | ✅ (Grok Build: no permission alerts) | ➖ | ➖ | ✅ |

**Open session** shows a session that runs on a server only when it is in Orca. One that has ended goes on in a new tab of your Mac, over SSH.

## Install

Open [Dember.dmg](https://github.com/dember-app/dember/releases/latest/download/Dember.dmg) and drag Dember into your Applications folder.

| | You need | What for |
|---|---|---|
| **Required** | macOS 26 or later, Apple silicon | |
| | At least one of [omp](https://omp.sh), [Claude Code](https://code.claude.com), [Codex](https://openai.com/codex), [OpenCode](https://opencode.ai), Copilot CLI, Antigravity CLI and Grok Build, on this Mac or on a server | The agents that Dember watches |
| | Apple’s Command Line Tools | Reading the sessions. Install: `xcode-select --install` |
| **Optional** | omp, logged in to Claude | Telling questions from reports, and ready answers |
| | [Orca](https://orca.dev) | Answering omp on a server from Dember |

The first start shows what is missing.

## Usage

| | |
|---|---|
| Click | See all the work |
| Drag | Move it |
| Scroll | Make it bigger or smaller |
| Right-click | Hide it, keep it quiet, change its look, open the settings, quit |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> | Call it to the pointer, send it back |

The [guide](docs/guide.md) tells you what the faces mean, how to add a server, and what to do when something is wrong.

## FAQ

**Does it work with Claude Code or Codex?**<br>
Yes. You see what every session is doing and are told when one needs you. You can allow and choose in Codex CLI at once, and in Claude Code once you have connected it in the settings. The Codex app can only be watched. The [tables above](#does-it-work-with-my-setup) have the other tools and the terminals.

**Does my work leave my Mac?**<br>
Yes, one part: the end of every finished omp reply goes to Anthropic’s Claude, through your own omp login. That is how Dember tells a question from a report. You can switch it off in the settings, and for the other tools it is off from the start. Dember itself has no server and collects nothing. See [privacy](docs/privacy.md).

**How do I update or remove it?**<br>
Download it again and replace the old one. Your settings stay. To remove it, choose **Quit Dember** in its menu and put the app in the Trash.

## Feedback

Found a bug, or have an idea or a question? [Open an issue](https://github.com/dember-app/dember/issues/new/choose), in English or Korean. Report security problems to [security@dember.app](mailto:security@dember.app).

<sub>The source code is not public.</sub>
