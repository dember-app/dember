# Privacy

English · [한국어](privacy.ko.md) · [Dember](../README.md)

Dember has no server and no account of its own. It collects no statistics.

As of Dember 0.1.14.

## What it reads

- The files and databases in which the tools keep their sessions, on this Mac and on the servers you choose. Dember never changes them. For counting tokens it takes only days, models, numbers and costs from them. On a server whose account several people share, you see their sessions as well.
- Two files in which tools collect what you have typed. From `history.jsonl` of Claude Code it takes only which sessions you ended with `/exit` or `/quit`, and when. From `prompt_history.jsonl` of Grok Build it takes your first and your last words in each session, and when you said the last.
- What Claude Code says about its running sessions and about those in the background that wait for you. Dember asks it with `claude agents --json`.
- When you open the token page: the mail address, the IDs of the organization and the account, the plan, the used limits and the saved resets (with which you can reset a limit yourself) of the accounts that are signed in to omp, Claude Code and Codex on this Mac. Dember asks with `omp usage`, with `claude auth status` and `/usage`, and with `codex app-server`. It does not read login tokens.
- Which agent tools, terminals and editors are on this Mac, the version of each tool and how it was installed. From `settings.json` of Claude Code it takes only the update channel.
- The names of the running programs and when they began. For the programs of your account it also reads the command lines, and for the tools the files they hold open and the folders they work in. Dember looks every few seconds, on this Mac and on those servers, to know which sessions run.
- The environment variables of the running tools, and of the `tmux` or `ssh` in which you see them, on this Mac and on those servers. They can hold API keys. Dember looks only for these, and neither keeps nor sends any other:
  - The Orca tab of the session: `ORCA_TERMINAL_HANDLE`
  - The folder of the tool: `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `COPILOT_HOME`, `GROK_HOME`, `HOME`
  - Where programs are: `PATH`
  - How Claude Code was started: `CLAUDE_CODE_SKIP_PROMPT_HISTORY`. Once it is connected also `CLAUDE_CODE_ENTRYPOINT`, `CLAUDE_CODE_SESSION_ATTENDED`, `GROK_SESSION_ID` and `GROK_HOOK_EVENT`. `CLAUDE_PLUGIN_ROOT` and `DEMBER_MAILBOX` say where the files that Dember has put there and its notes are
  - Before a bubble appears and when you open a session, the address that Warp has given to its pane: `WARP_FOCUS_URL`
  - When you open a session on a server, the address from which its terminal is logged in: `SSH_CONNECTION`
- Before a bubble appears and when you open a session: which app is in front, and which tabs are open in Orca, iTerm, Terminal, Ghostty and tmux, by their IDs. It does not use their titles. For a session on a server it also looks for the `ssh` on this Mac that is connected there.
- What Codex, OpenCode 2 and the tools that you have [connected](guide.md#answer-from-here) ask: the command that they want to run, the changes that they want to make in files, their question and the choices. Codex and OpenCode 2 ask through a server of their own on the same computer, and Dember speaks to that one only. It reads the password of the OpenCode server to use it, and writes it down nowhere.
- When omp wants to change a file, write over it or delete it, and when Claude Code wants to write over one, only take something out of one, or change a notebook: that file, to show which lines change and to see whether they stand there as the agent says. Nothing of it leaves this Mac.
- The screen of a tab, right before Dember types an answer into omp in Orca. It only looks for unfinished text in the input box. When Dember asks Orca which tab is in front, Orca also sends the last lines of that tab. Dember does not use them.
- Only if you [switch Aside on](guide.md#chats-of-aside): the list of its chats, and the last reply, the question and the tasks of those that are at work, wait for you or have a reply that you have not seen. Dember asks with `aside session list` and `aside session inspect`. It does not read what is said in a chat once it knows that you have seen it. When you leave a chat within seconds of its reply, it may still read that reply. It drops incognito chats from the list at once. While Aside is in front, it also looks at the address of the tab in front, and at those of all tabs when you open a chat, only to tell whether that is the chat. It sends none of this, and [keeps](#what-it-keeps) only the IDs of the chats.
- The names and addresses of servers in your SSH config, Orca, NetBird and Tailscale, when you set Dember up, add servers or click a server in the settings. It connects only to those you choose.
- Where your pointer is, and whether you have just touched the keyboard or the mouse. It reads which keys you press only while you set a shortcut in the settings, and takes no pictures of your screen.

## What it sends

Without omp, or with [Reading Replies](guide.md#reading-replies) off, no reply of an agent goes to a model. Up to three that are being read when you switch it off may still go on for up to a minute.

| Where | What | When |
|---|---|---|
| Anthropic’s Claude Sonnet, through your omp login. With several Claude accounts omp chooses one. It goes to no other maker, whatever other models you have set in omp. Only if you have given omp another address for Anthropic, it goes there | The end of a finished reply, up to 6,000 characters. The model tells whether it is a question, finds the sentence that asks and what happens if you say yes, and prepares two answers. The instructions that you have written for omp do not go along. omp adds the date, the name of an empty folder, your version of macOS and the kind of processor. Each reply counts towards your limits or your API bill | Only after you have agreed. After every finished omp reply that one of Anthropic’s models has written, through Anthropic itself. When you agree or switch more of it on, when Dember starts and when you resume a session, also the last reply of each open session, unless [what the model said about it](#what-it-keeps) is still there. Replies in omp that another maker’s model has written, and the replies of the other tools, only if you switch them on. From a server only while **Read replies from this server, too** is on for it, at most 60 an hour from each. Tries that Claude refuses do not count, and it counts anew when Dember starts or you rename the server. Chats of Aside never |
| The providers of your models, through omp, Claude Code and Codex | A request for how much of your limits is used | When you open the token page. While it is open, at most every minute through omp and usually every 5 minutes through the others, and at once when you refresh it |
| models.dev | A request for the price list of the models | Once a day when you open the token page, and again after an hour when that did not work. At once when you count everything again. Also when you forget the tokens of a server. Not if you use omp only and have set no address of tokscale |
| tokscale.ai | A request for the public profile of your token use there | Only if you have [set its address](guide.md#token-use). When you open the token page, every 10 minutes while it is open, when you refresh it, and when you forget the tokens of a server |
| registry.npmjs.org, formulae.brew.sh | A request for the newest versions of the agent tools found on this Mac. They can see which tools these are, and of OpenCode whether it is 1 or 2. The versions you have are not sent | Once a day when you open the page of the first start or **Settings › Connections**, and again after an hour when that did not work |
| dember.app, delivered by Cloudflare | A request for the file that names the newest Dember. Neither the version you have nor any of your work goes along. Cloudflare can see the internet address that asks | Once a day while Dember runs, after the first set-up, and again after an hour when that did not work |
| The services that omp and Codex ask by themselves when Dember starts them, such as registry.npmjs.org, github.com and makers of models | Requests for lists of models and for new versions. None of your work is in them | When a reply is read, when you send a prepared answer to Codex, and while the token page is open |
| The servers you choose, over SSH. With Orca on a server, new tabs and your answers to omp there go through Orca’s own connection | The programs that read the sessions and count the tokens there, the name you gave the server, and all your hidden words, so that hidden work never leaves it. Which session you open or end there, and the answers that you give to it. For counting tokens also what it has counted there before, when your days begin, and the price list | While Dember runs. For counting tokens only while the token page is open, and once when you forget the tokens of a server |

While a reply is sent or a session is opened, the words of the reply and the name of the folder can stand for a moment on the command lines of Codex, Orca, osascript, open and ssh. Of a session that was opened again in a new tab they stay there until that tab is closed. Other accounts of the same computer can see them.

If omp is on this Mac, Dember asks at the first start whether it may send replies, and sends none before you agree. If you have used Dember since before it asked, you are not asked, and it is as you had it: replies of omp are read unless you have switched that off.

This is how you stop each of them:

- **Replies**: switch the tool off under **Settings › Connections › Reading Replies**, or [keep some of your work out of it](#keep-something-out).
- **Limits and prices**: only the token page asks for them, and for prices also **Forget Its Tokens** in the settings of a server.
- **What omp and Codex ask by themselves**: nothing, as long as no reply is read, you send no prepared answer to Codex and the token page is closed.
- **tokscale.ai**: [take its address out](guide.md#token-use) again.
- **Newest versions**, of Dember and of the tools: switch off **Look for New Versions** under **Settings › Connections**. The page of the first start has asked once for those of the tools before that.
- **Servers**: switch the server off or [remove it](guide.md#watch-a-server) under **Settings › Connections**.

## What it puts into your tools

Only into those for which you have clicked **Connect**. **Disconnect** in **Settings › Connections › Agent Tools** deletes it, but for a file that you have changed yourself. The settings of the tools stay as they are.

| Tool | Where | What it does |
|---|---|---|
| Claude Code | `~/.claude/skills/dember`, and the same in the folder of every other account that is in use when you connect or when Dember starts | Tells Dember what is asked, and puts the answer that you clicked into the session |
| omp | `~/.omp/agent/extensions/dember` | The same |
| Grok Build | `~/.grok/hooks/dember.json` and `~/.grok/hooks/dember` | Tells Dember when it waits for permission or has stopped with an error, and that a session has begun |
| VS Code and the editors that take the same extension | As the extension `dember.dember` of the editor | Shows the terminal or the Claude chat that Dember looks for when it is in that window. It reads neither your files nor what is on the screen |

Dember and the tools leave notes for each other in the folder `~/Library/Application Support/app.dember.mac/mailbox` on this Mac. Other users cannot read it.

- **A question** holds what is asked, such as the command, the lines that would change in a file, the choices or a plan, with the ID and the folder of the session. It is deleted once it has been answered, and so is the answer. Without an answer it stays as long as the tool asks, for Claude Code at most 24 hours. If the Mac is cut off meanwhile, it stays until Dember runs again.
- **A sign of life** with the ID of the session is there as long as a connected session is open. When a tool is cut off, it stays until Dember starts after 14 days have passed.
- **The last notice** of each session of Grok Build holds up to 2,000 characters of what was said in it, and stays until the next one. After 14 days Dember deletes it at its next start, or, when Dember has not run for so long, the hook does so the next time it runs. While Dember is off, this hook notes only that a session has begun, waits or has stopped with an error, and since when.

When you remove Dember, this folder stays. The [guide](guide.md#remove-dember) says how to delete it.

## What it keeps

All of it is kept on this Mac only: in the folder `~/Library/Application Support/app.dember.mac` and in the settings of macOS for `app.dember.mac`. The [guide](guide.md#remove-dember) says how to delete both.

- Your settings, with the addresses of your servers and your hidden words.
- What the model said about the last reply of each session: what is asked, the sentence of the reply that asks it, what happens if you say yes, the two answers, and when it was read. It is deleted when the session gives another reply or is gone from the list, but not when you only hide the session. If its computer has not answered since Dember was started, or if you have switched the server off or removed it, it is deleted 14 days after it was read.
- The IDs of the sessions that you have hidden or ended, that had stopped before Dember first saw them, or that went on on another computer, and the settings folder of Claude Code that each session ran with last. For a session on a server also the address of the server. When you remove the server, the IDs and the address stay, and the folder does not.
- When each computer was heard last, with the IDs of the sessions and chats that ran on it then. When you remove a server, this is deleted for it.
- The token counts of the last 12 weeks: the addresses of the computers, days, models and amounts, with IDs in place of the names of folders and sessions. Those of a server that you have switched off or removed go all together when you open the token page and the last day is older than that. Also when each computer was counted last, and the price list of the models.
- For each account the last limits and saved resets, the plan, the tools and folders in which it is signed in, and when the login file of Codex last changed. In place of the mail address and of the IDs of the organization and the account it keeps values that only tell whether two accounts are the same, and the first letter of the mail domain.
- Where the files are that it has put into your tools, with their checksums.
- The newest versions of Dember and of the tools, with the time when it asked, of which newer Dember it has told you, and of which versions of tools that it cannot read them.
- The IDs of the sessions to which you have sent an answer that Dember had prepared, until Dember starts again.
- An empty file that says that Dember is running. When a file with token counts cannot be read any more, it stays there as well.

A report is made only when you click **Copy Report**, and goes to the clipboard. It has versions, counts, times and words chosen by the tool, but no folders, titles, words of yours or names of servers. Nothing is sent by itself.

## Keep something out

Add a word under **Settings › Connections › Hidden Words**. Sessions with this word in their folder, their title or your first message are neither shown nor sent to a model. Chats of Aside with it in their title are not shown, either. For the folder, Dember compares the whole path below your home folder. Capital and small letters count as the same.

Dember does not look for the word elsewhere in the conversation. The tokens of these sessions still count, without any name. Replies that were read before you added the word, or before you switched reading off, have already been sent.

The words themselves go to every server that you have chosen, for the work is left out there.

**Hide** in the list is something else. It only takes a session out of the list until there is news, and its replies are still read. A chat of Aside that you hide while it is at work also comes back when Dember starts again, or when you change the hidden words or what Dember shows of Aside.

Before you share your screen or give a talk, switch on **Hide Bubble Contents** in the menu of a right click. A bubble then only says that you are needed, and shows the rest while you point at it.
