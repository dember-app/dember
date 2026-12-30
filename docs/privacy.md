# Privacy

English · [한국어](privacy.ko.md) · [Dember](../README.md)

Dember has no server and no account of its own. It collects no statistics.

## What it reads

- The session files and databases that the tools write which it watches, on this Mac and on the servers you choose. It never changes them. For counting tokens it takes only days, models and numbers from them.
- What Claude Code says about its running sessions: Dember asks it with `claude agents --json`.
- The file in which Claude Code keeps what you have typed (`history.jsonl`). Dember only looks for the sessions that you ended with `/exit`.
- The environment variables of the running tools, on this Mac and on those servers. They can hold API keys. Dember looks only for the Orca tab of the session, and for the folder and the program of the tool, and neither keeps nor sends anything else from them. When you open a session, it also looks for the address that Warp has given to its pane.
- Which programs run on this Mac, and the names of the open tabs of iTerm, Terminal, Ghostty and tmux, when you open a session.
- What the tools ask that you have [connected](guide.md#answer-from-here), and Codex and OpenCode 2: the command that they want to run, their question and the choices. Codex and OpenCode 2 ask through a server of their own on the same computer, and Dember speaks to that one only. It reads the password of the OpenCode server to use it, and writes it down nowhere.
- Whether there is unfinished text in the input box of that tab, before it sends an answer there.
- The names of servers in your SSH config, Orca, NetBird and Tailscale. It connects only to those you choose.

## What it sends

| Where | What | When |
|---|---|---|
| Anthropic’s Claude Sonnet, through your omp login | The end of a finished reply, up to 6,000 characters, also from your servers. The model tells whether it is a question and prepares two answers. This counts towards your limits or your API bill | After every finished reply of omp, and at the start for those that have come in meanwhile. For the other tools only if you switch it on |
| The providers of your models, through omp | A request for how much of your limits is used | Every minute while the token page is open |
| models.dev | A request for the price list of the models | Once a day when you open the token page, and again after an hour when that did not work. Not if you use omp only and have set no address of tokscale |
| tokscale.ai | A request for your public profile there | When you open the token page, and every 10 minutes while it is open, only if you have [set its address](guide.md#token-use) |
| The servers you choose, over SSH | The programs that read the sessions and count the tokens there, the name you gave the server, and your hidden words, so that hidden work never leaves it. For counting tokens also what it has counted there before, when your days begin, and the price list | While Dember runs |

You can switch the first of these off under **Settings › Connections › Reading Replies**, or keep only some of your work out of it.

## What it puts into your tools

Only into those for which you have clicked **Connect** in **Settings › Connections › Answer from here**, and **Disconnect** deletes it. The settings of the tools stay as they are.

| Tool | Where | What it does |
|---|---|---|
| Claude Code | `~/.claude/skills/dember`, and the same in the folder of every other account | Tells Dember what is asked, and puts the answer that you chose and the words that you sent into the session |
| omp | `~/.omp/agent/extensions/dember` | The same |
| Grok Build | `~/.grok/hooks/dember.json` and `~/.grok/hooks/dember` | Tells Dember when it waits for permission or has stopped with an error |
| VS Code and the editors that take the same extension | As the extension `dember.dember` of the editor | Shows the terminal or the Claude chat that Dember looks for when it is in that window. It reads neither your files nor what is on the screen |

Dember and the tools leave notes for each other in the folder `~/Library/Application Support/app.dember.mac/mailbox` on this Mac. Other users cannot read it, and a note is deleted once it has been used.

## What it keeps

Your settings, what the model said about your latest replies, and the token counts of the last 12 weeks: days, models and amounts, with numbers in place of the names of folders and sessions. Also where the files are that it has put into your tools, with their checksums. All of it is kept on this Mac only.

## Keep something out

Add a word under **Settings › Connections › Hidden Words**. Sessions with this word in their folder name or title are neither shown nor sent. Their tokens still count, without any name.
