<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="pictures/logoDark.svg">
    <img src="pictures/logoLight.svg" width="280" alt="Dember">
  </picture>
</p>

<p align="center">A small ember on your Mac that lights up when your coding agents need you.<br>Works with <a href="https://omp.sh">omp</a>.</p>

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
- **Answer on the spot**: pick one of two ready answers, and the agent goes on. For sessions in [Orca](https://orca.dev).
- **All your work in one list**: the sessions that need you come first.
- **Your servers, too**: their sessions stand beside those of your Mac, over SSH.
- **Comes when you call**: press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> and it flies to your pointer.
- **Token use**: by day, by model and by machine.

## Install

Open [Dember.dmg](https://github.com/dember-app/dember/releases/latest/download/Dember.dmg) and drag Dember into your Applications folder.

| | You need | What for |
|---|---|---|
| **Required** | macOS 26 or later, Apple silicon | |
| | [omp](https://omp.sh) with access to Claude | The agent that Dember watches |
| | Apple’s Command Line Tools | Reading the sessions. Install: `xcode-select --install` |
| **Optional** | [Orca](https://orca.dev) | Answering from Dember and opening sessions |
| | [Bun](https://bun.sh) | Seeing your token use |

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
Not yet. Today it works with omp. Others will follow.

**Does my work leave my Mac?**<br>
Yes, one part: the end of every finished reply goes to Anthropic’s Claude, through your own omp login. That is how Dember tells a question from a report. It cannot be switched off yet. Dember itself has no server and collects nothing. See [privacy](docs/privacy.md).

**How do I update or remove it?**<br>
Download it again and replace the old one. Your settings stay. To remove it, choose **Quit Dember** in its menu and put the app in the Trash.

## Feedback

Found a bug, or have an idea or a question? [Open an issue](https://github.com/dember-app/dember/issues/new/choose), in English or Korean. Report security problems to [security@dember.app](mailto:security@dember.app).

<sub>The source code is not public.</sub>
