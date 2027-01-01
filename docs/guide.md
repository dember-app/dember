# Guide

English · [한국어](guide.ko.md) · [Privacy](privacy.md) · [Dember](../README.md)

To open the settings, right-click Dember and choose **Settings…**.

## What the faces mean

<table>
  <tr>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodWorking.png"><img src="../pictures/moodWorking.webp" width="250" alt=""></picture><br><b>Working</b><br>An agent is at work</td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodAsking.png"><img src="../pictures/moodAsking.webp" width="250" alt=""></picture><br><b>Needs you</b><br>One cannot go on without your answer</td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodHappy.png"><img src="../pictures/moodHappy.webp" width="250" alt=""></picture><br><b>Has replied</b><br>A reply has just come in</td>
  </tr>
  <tr>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodAsleep.png"><img src="../pictures/moodAsleep.webp" width="250" alt=""></picture><br><b>Asleep</b><br>No session is open</td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodHurt.png"><img src="../pictures/moodHurt.webp" width="250" alt=""></picture><br><b>Hit an error</b><br>A session has stopped</td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/moodLost.png"><img src="../pictures/moodLost.webp" width="250" alt=""></picture><br><b>Offline</b><br>No machine can be reached</td>
  </tr>
</table>

## Answer a question

| What the agent asks | What the bubble shows |
|---|---|
| A question at the end of its reply | Two ready answers, and what happens if you say yes, if you have omp, logged in to Claude, and [Reading Replies](#reading-replies) is on for the tool |
| Whether it may run a command | The command, with **Allow** and **Deny** |
| Whether it may change files | Each file with its size and the lines that change, with **Allow** and **Deny** |
| To choose one of several things | These choices. If the agent says something about them, **Show all** has it |

Above the question stand the computer, the project and the tool. When a command would run in another folder, that folder stands there, too. When the name of a file is a link, or leads through one, the place where the file really lies stands below it: `→ ~/notes/todo.md`.

Click one, then click again to confirm. For any other answer, click **Open session**. When a command, a change or a question is long, click **Show all**, read it to its end in the list, and answer with the buttons below it. When a file changes while the question waits, and the question would say something else by now, your **Allow** is not passed on: Dember asks again and shows it as it is now. When the file cannot be read any more, it asks again without buttons.

In these cases you see what is asked, but no buttons. Open the session and answer there.

- There are several questions, or you may choose several things.
- It is longer than 2,000 letters or 60 lines.
- It is not certain what would change in a file. omp also finds its place by lines that are only similar, so the lines to be changed have to stand in the file word for word, and only once. With `edit.mode` set to `hashline` or `magic`, there are never buttons when omp edits a file.
- There are characters in it that cannot be seen.
- Codex asks for more rights.

For a question at the end of a reply, **Show all** opens the list at the passage in which the agent asks, and for choices at what the agent says about each of them. If the bubble has no **Open session**, you find it in the list.

To answer omp and Claude Code in the bubble, [connect](#answer-from-here) them first. That holds for Claude Code in the Claude app and in VS Code, too. Only ready answers to omp in Orca work without that. Codex CLI and OpenCode 2 need no connecting. Answer all other tools in their own window.

A question that comes while you are away waits until you touch the keyboard or the mouse again.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/questionEnglish.png"><img src="../pictures/questionEnglish.webp" width="700" alt="A question comes in and is answered with two clicks"></picture></p>

## See all the work

Click Dember.

| Group | Meaning |
|---|---|
| Needs you | Cannot go on without your answer |
| Idle | Has replied and waits for your next word. It stays here as long as it runs, even for days |
| Working | The agent is at work. Small embers are its subagents |
| Done | Sessions that have ended. Click their number at the top of the list to see them |

Without omp, or with [Reading Replies](#reading-replies) off, a question at the end of a reply stands under “Idle” and not under “Needs you”.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/listEnglish.png"><img src="../pictures/listEnglish.webp" width="560" alt="The list of all sessions"></picture></p>

## Open a session

**Open session** brings its tab to the front. The [compatibility tables](../README.md#terminals-and-editors) say in which apps. Of the sessions that run on a server, it can show those in Orca, and those in a tab of this Mac that is logged in there directly with `ssh`. It cannot show those that go through a jump host, run in tmux on the server or share an SSH connection. The first time, macOS asks whether Dember may control iTerm, Terminal or Ghostty. A session that has ended comes back in a new tab and goes on with the account that it ran with last. Choose the app for that tab in **Settings › Connections › Open sessions in**. **Automatic** takes the first of Orca, iTerm, Terminal and Ghostty that is running, or else the first that is installed. [Chats of Aside](#chats-of-aside) open in Aside.

## End a session

Right-click a session and choose **End session**. It works in every terminal. End Codex, OpenCode and the chats in apps and editors in their own window. The conversation stays, and **Resume session** takes it up again. The tab of the terminal stays open. When the session is at work, Dember asks once more. Chats of Aside are [archived](#chats-of-aside) instead.

A session that quit in the middle of its work stands under Needs you, also when it did so while Dember was closed. One that quit before you first started Dember or added its server goes to Done, and so does one that Dember has already seen like that the last time it ran.

A session also goes to Done when you only close its tab or window. To keep such sessions under Idle, change **Settings › General › Sessions with a closed terminal**. When you are done with one, right-click it and choose **Move to Done**.

## The tools it watches

There is nothing to set up for watching. Dember shows the sessions that you started yourself. Only the [chats of Aside](#chats-of-aside) have to be switched on, and Grok Build has to be [connected](#answer-from-here) before Dember hears that it waits for permission.

The [compatibility tables](../README.md#does-it-work-with-my-setup) say what works with which tool, terminal and server. Here are only the things to know.

After an error omp tries again by itself. Dember tells you when it has not gone on after a minute, or at once when omp has given up. Sessions of `omp --profile` are shown as well. Connecting works for the usual profile only: when a session of another one asks for permission or lets you choose, answer in its window.

Claude Code needs version 2.1.212 or later, and 2.1.333 or later to be connected. A session shows “Claude Code does not say what it is doing” when its version is too old, or when somebody has switched off its agent view, by which it tells that to other programs. Of sessions inside a container Dember cannot tell whether they run, so make sure that such a session has ended before you resume it.

Codex CLI and OpenCode 2 need no connecting: Dember asks and answers them the way that they offer to other programs on the same computer. Some things to know:

- A Codex session stays under Idle for about a minute after you have closed its tab. Codex keeps it for so long.
- When the Codex app or the Codex chat in VS Code waits for your permission, or Codex started with `--no-daemon`, `--profile`, `--strict-config` or a setting changed by `-c`, Dember can only tell from its records, and there are no buttons. It tells you at once when Codex asks for a permission alone. For a command outside of the sandbox, a change of files, a forced deletion such as `rm -rf`, or a command in an untrusted project, it tells you when Codex has been silent for about 35 seconds. During long work it may be later, or tell you again of something that you have already allowed. It may not notice when Codex asks whether it may use a tool of an MCP server.
- Sessions of the OpenCode desktop app are in the list, too. **Open session** goes on with them in a new tab of your terminal.
- When one message of OpenCode 2 asks for several permissions, **Deny** refuses all of them that are still open. It is the same in its own window.
- OpenCode 2 goes on working after you have closed its window. When a reply has come that you have not seen, the session stays under Idle until you look at it, for a day at most.
- When OpenCode 2 has moved a long command to the background and replies, Dember waits until the command is done before it tells you, for 15 minutes at most. With Reading Replies on, it tells you of a question or a finished report at once.
- Dember asks only the service that the windows of OpenCode 2 on this computer share. With a server of its own (`--standalone`, `opencode serve`), a service at a network address or one that was moved with `XDG_STATE_HOME`, a session that waits for your permission looks as if it were at work. OpenCode whose records were moved with `XDG_DATA_HOME` or `OPENCODE_DB` is not seen.
- What an MCP server itself asks, and not the agent, shows only in the window of OpenCode 2.
- With several windows of OpenCode 1 in one folder, it is not always certain which sessions run. Dember does not open such a session a second time.
- That OpenCode 1 waits for your permission, Dember can only tell from its records: for commands and reading a file after 2 seconds of silence, for changing a file after 5 to 15. It does not notice when OpenCode 1 asks about searching for files, a web page or a tool of an MCP server.
- You can use OpenCode 1 and 2 side by side: the sessions of both are in the list. A session that both have is shown as it stands in the one in which you used it last.
- Dember can also answer Codex and OpenCode 2 on a server, but this has not been tried on a real one yet.
- One window of Copilot CLI, Antigravity CLI or Grok Build can hold several sessions. Dember does not end such a window, for the others would end with it.
- When Copilot CLI or Grok Build waits for a form or a sign-in of an MCP server, or for a change of mode, Dember cannot know it. The session then looks as if it were at work.
- Antigravity sessions opened with `agy agentview` are watched as usual, but **Open session** cannot show their window.
- Copilot inside of an editor (Zed, JetBrains) shows, too. Answer it there. This has not been tried in a real editor yet.

## Chats of Aside

Dember can also watch the agent of the browser [Aside](https://aside.com). This is off at first. Right-click Dember, open the settings, and switch on **Aside** at the end of **Connections › Agent Tools**. It is on the page of the first start, too. If the switch cannot be used, the Aside CLI is missing: install it in Aside, under **Settings › Developers**, and open the settings of Dember again.

A chat stays in Aside until you archive it. So the list of Dember has only those with something to do or to read.

| In Aside | In Dember |
|---|---|
| At work | Under **Working**, with what it still has to do |
| Asks you something or waits for a confirmation | Under **Needs you**, with a bubble. The choices are shown as text: click **Open session** and answer in Aside |
| Has replied | If you have not seen it yet, a bubble, and it stands under **Idle**. Once you have seen it in Aside, it leaves the list |
| Stopped by an error | Under **Needs you**, until you have seen it in Aside |
| Its reply or error seen, stopped by you, archived, or incognito | Not there |

- There is no bubble for the chat that you are looking at. If it is on the screen but you are using another app, there is one.
- In place of End session, a card has **Archive**. It takes two clicks, and a chat that is at work or waits for you stops. The right-click menu has it, too. To bring one back, go to the archived chats in Aside.
- When you switch **Aside** on in the settings, macOS asks whether Dember may control it. If the app Aside was closed then, it asks when you first open a chat. That is only used to see which chat you are looking at, and to open a chat.
- Without it Dember cannot open a chat. And when Aside has several windows, a reply that can be seen in any of them counts as seen and may leave the list. To allow it later, switch **Aside** on below Dember in **System Settings › Privacy & Security › Automation**.
- Once **Aside** is on, three more switches stand below it. **Bubble when a chat needs an answer** and **Bubble when a reply has come** can be switched off one by one, and errors go with the first. The routines of Aside are only there with **Show scheduled tasks too**.
- Dember only looks while the app Aside is open. It opens Aside for one thing alone: when you click **Open session**.
- Aside tells you about the same things. If that is too much, switch its alerts off in Aside, under **Settings › Notifications**.
- Requests for a permission or a password, and routines, are built but have not been tried with the real Aside yet.

## Answer from here

omp and Claude Code have to be connected once. The one exception: ready answers reach omp in Orca without connecting. Click **Connect** for each of them, on the page of the first start or in **Settings › Connections › Agent Tools**. When a tool that is not connected asks for permission, its card in the list and the bubble offer to connect it, too. If you do not want that, click **Do Not Show Again** on the card. Dember puts a small file into the tool’s own folder, and **Disconnect** deletes it. The settings of the tool stay as they are.

The line of the tool then says “Connected”, and it works in sessions that you open from then on. End a session that is open already and resume it.

| You can connect | What for |
|---|---|
| omp | Allow, and ready answers |
| Claude Code | Allow and choose. With omp, logged in to Claude, ready answers, too |
| Grok Build | Being told when it waits for permission. Grok then asks once in every new folder whether you trust that folder |
| VS Code | Showing the right terminal tab and Claude chat in the editor, with a small extension. Cursor (now the Grok Build editor), Windsurf (now Devin), VSCodium and Kiro get it, too, but have not been tried. It only works in windows that use the default profile of the editor |


- The tool still asks in its own window, just as before. Answer in either place: the first answer counts.
- While Dember is not running, the tool works as if it were not connected.
- Dember has no “always allow”. Choose that in the window of the tool.
- To allow changes of files here, omp has to be 19.8.16 or later, and a session that was open while Dember was updated has to be opened again.
- What omp asks about its restricted folders can only be answered in its window.
- A question of Claude Code can be answered here for 24 hours, after that in its window.
- Connecting is only for the sessions on this Mac. No file is put on a server: what works there is in the [compatibility tables](../README.md#servers-over-ssh), and what Dember sends there to watch it is in [Privacy](privacy.md#what-it-sends).
- When some sessions have to be opened again before they can be answered here, their number stands below the name of the connected tool. These are the ones from before you connected it.

## Versions of the tools

The page of the first start and **Settings › Connections › Agent Tools** show the version of each tool. When there is a newer one, it stands beside it, and **Copy Command** copies the command that installs it. Dember looks for the newest version of the way you installed the tool, such as npm or Homebrew. It never updates a tool itself. To stop looking, switch off **Look for New Versions**.

## New versions of Dember

Once a day Dember asks dember.app for its newest version. When there is a newer one, it tells you once in a bubble, and the top of the settings window keeps a link such as **Get 0.1.15**. Both open the place to download it. Dember does not replace itself: quit it, put the new one in the place of the old one, and [allow it](../README.md#install) as you did the first time. To stop asking, switch off **Look for New Versions** in **Settings › Connections**.

## When Dember cannot read a tool

When a tool writes its records differently in a new version, Dember may not be able to read them. It tells you once in a bubble and writes “Cannot read it” beside the tool in **Settings › Connections › Agent Tools**. Meanwhile, look into the windows of that tool yourself. Click **Copy Report** and paste it into an [issue](https://github.com/dember-app/dember/issues/new/choose): that helps to repair it.

## Reading Replies

Switch it on or off for each tool in **Settings › Connections › Reading Replies**. When it is on, Dember tells a question at the end of a reply from a report, and prepares two answers. The answers come in the language in which the agent has written. When the model takes longer than 15 seconds, Dember first tells you that a reply has come, and tells you once more if it was a question. If you have omp, Dember asks at the first start, and sends no reply before you agree. When you close that window it stays off; you can switch it on here at any time. If you have used Dember since before it asked, you are not asked, and it is as you had it.

omp is an agent of its own that you install. The login of Claude Code is not enough for reading replies. With reading off you are still told when a reply has come, and you can still allow. To keep some work out, add a [hidden word](privacy.md#keep-something-out) before you switch it on, for the replies that are there already are read at once. The page of the first start has a field for these words, too.

In omp, only replies written by Anthropic’s models are read. For the others, switch on **Also read omp replies written by other makers’ models**. The end of the reply goes to Claude through your omp login, so think of whose account that is before you switch it on for another tool. The chats of Aside are never read this way.

## Watch a server

Open **Settings › Connections › Add Servers**. Dember lists the names it finds in your SSH config, Orca, NetBird and Tailscale. You can also type an address.

The server needs at least one of the tools, Python 3.9 or later, and a login with your SSH key, without a password.

Dember opens a connection of its own. A server that you can only enter by sharing a login that is already open, as with one-time codes, cannot be watched.

| Dember says | What to do |
|---|---|
| “Needs a login key” | Leave your key there, in a terminal: `ssh-copy-id name`. If an app such as 1Password keeps your key, name it with `IdentityAgent` in `~/.ssh/config`: Dember does not see what only your shell sets |
| “First connection to this server” | Log in once in a terminal: `ssh name` |
| “Not the server it was before” | Only if you know that the server is new: `ssh-keygen -R name`, then `ssh name`. Otherwise somebody may stand in for it: do not connect |
| “No connection” | Check the address and the network. If a jump host stands in between, also check in a terminal that you can log in there |
| “macOS may be keeping me from your network” | Switch Dember on in **System Settings › Privacy & Security › Local Network**, then check again. If it is on, the server is off |
| “Python 3 is missing” | Install Python 3.9 or later on the server |
| “The program that reads the sessions ended at once on the server” | Click the server in the settings, then **Check Connection** |
| “It sent too much, so I cut the connection” | Check whether this server can still be trusted |
| “Connected, no sessions yet” | Nothing. It is ready |

When a server refuses, Dember tries again after 1 and 5 minutes, then every 15 minutes. Once you have repaired it, click **Try Now** in the list.

Replies from a server that you add are not [read](#reading-replies). Click the server in the settings and switch on **Read replies from this server, too**: Dember then reads up to 60 an hour. For servers that were added before there was this switch, it is on.

Click a server in the settings to see what Orca calls it, and choose another name when it is the wrong one.

Do not add one server under two addresses. Dember takes it for two servers then, and tells you everything twice.

To stop watching a server, switch it off in **Settings › Connections**, or click it there and then **Remove**.

<p align="center"><img src="../pictures/serversEnglish.png" width="400" alt="Choosing the servers"></p>

When a connection is lost, a small ember drifts off and turns to ash. Point at Dember to see which server it is, and since when.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lostEnglish.png"><img src="../pictures/lostEnglish.webp" width="560" alt="A server is lost and comes back"></picture></p>

## Call it

Press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>. You can choose other keys in the settings. There you can also give keys to **Open the waiting session** and **Close the bubble**. There is no key for Allow and Deny.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/call.png"><img src="../pictures/call.webp" width="560" alt="Dember flies to the pointer and back"></picture></p>

It takes another way each time, one that suits where you call it from. When the pointer is below, it falls. When it is above, a thread of light may pull it up. When it is on the next monitor, it may peek round the edge before it comes over. When it needs you, it takes only the fast ways.

## What it does by itself

- Stroke it from side to side with the pointer: it shuts its eyes and likes it. Drag it and shake it hard: it gets dizzy.
- A short gesture tells you that a reply has come or that one of the agent’s tasks is done.
- Now and then it does something that goes with winter, spring, the morning or the late night.

On battery and in Low Power Mode it rests from what it does by itself. With **System Settings › Accessibility › Motion › Reduce Motion** on there are no gestures, and when you call it, it is there at once without flying.

## Change its look

Right-click Dember and choose **Look**.

<table>
  <tr>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lookDember.png"><img src="../pictures/lookDember.webp" width="250" alt=""></picture><br><b>Dember</b></td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lookBar.png"><img src="../pictures/lookBar.webp" width="250" alt=""></picture><br><b>Bar</b></td>
    <td align="center" width="33%"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lookGrains.png"><img src="../pictures/lookGrains.webp" width="250" alt=""></picture><br><b>Golden grains</b></td>
  </tr>
</table>

In the same menu, **Quiet for a While** stops the speech bubbles. Afterwards Dember tells you of one question that came meanwhile and that you have not seen yet: the one that has waited longest. **Hide Dember** leaves only the icon in the menu bar, and **Show Dember** there brings it back.

Before you share your screen or give a talk, switch on **Hide Bubble Contents**. A bubble then only says that you are needed, and shows the rest while you point at it. It is on by itself while a display is mirrored. Dember does not recognise apps that share the screen. The list and the menu show everything as usual.

## Token use

Click Dember, then **Token use**. It shows the last 12 weeks, counted from the records of omp, Claude Code, Codex, OpenCode, Copilot CLI, Antigravity CLI and Grok Build. The first count takes a while, all others a moment. Claude Code throws its records away after 30 days, so Dember knows no more than that at first. What you have looked at here once stays, so open this page now and then. The amounts are what the tokens would cost at API prices, not your bill.

<p align="center"><img src="../pictures/tokensEnglish.png" width="400" alt="The token use by day and by model"></p>

The cards at the top show how much of their limits your paid accounts have used that are signed in to omp, Claude Code or Codex on this Mac. Each card names the tools that have the account, and an account in several tools still has one card. Free accounts, API keys that are billed by use, and accounts that are signed in only on a server have none. Of accounts with only a monthly limit, just those of Codex have one. When a tool gives no answer, its last numbers stay for a day, together with their age.

When a server gives no answer, the page shows what was counted there last, and when. If the numbers of one server look wrong, click it in **Settings › Connections**, then **Forget Its Tokens**. Dember counts anew what the records there still hold. Numbers whose records are gone do not come back.

When the price of a model is not known, only its tokens count, and the page says how many models the amount leaves out. Fast and slow modes of Claude Code and Codex count at their own prices. When the price list has none, the normal price counts, and the page names the model. If a price in the list was wrong and has been corrected, hold <kbd>⌥</kbd> and click the refresh button: everything that is still in the records is counted again, at the prices of today. Records that are gone keep their amounts.

Codex may compress its old records: to count those as well, Dember needs [zstd](https://formulae.brew.sh/formula/zstd). When you let Dember read replies, the tokens for that are not on this page, for they leave no record. Of omp, only sessions of the usual profile count.

You do not need tokscale. But if you submit your use to tokscale.ai, set your profile once. What you have used on machines and in tools that Dember cannot see is then added as **Other**:

```sh
defaults write app.dember.mac configuration -dict-add tokenUsage '{ profileURL = "https://tokscale.ai/api/users/NAME"; }'
```

To take the address out again, run the same command with `""` in place of the address.

## Start at login

Add Dember in **System Settings › General › Login Items**.

## Remove Dember

1. Click **Disconnect** for every tool in **Settings › Connections › Agent Tools**. Do this first, for it needs the app.
2. Take Dember out of **System Settings › General › Login Items** if it is there.
3. Choose **Quit Dember** in its menu and put the app in the Trash.
4. To delete all that Dember has stored, also what was asked in your sessions, delete the folder `~/Library/Application Support/app.dember.mac` and run `defaults delete app.dember.mac` in a terminal. The token counts cannot be brought back.

Is the app gone already? Install it again and begin with step 1, or delete the files in your tools yourself: [Privacy](privacy.md#what-it-puts-into-your-tools) says where they are. Left behind, they do not block a tool, and once the folder of step 4 is deleted they write nothing. As long as that folder is there, only what was put into Grok Build goes on writing into it for 14 days: when a session has begun, waits or has stopped with an error. Until you delete that, Grok also asks in every new folder whether you trust it. There is nothing to delete on a server.

## When something is wrong

| What you see | What helps |
|---|---|
| “‘Dember’ Not Opened” | Click **Done**, not **Move to Trash**, and [allow it](../README.md#install) |
| No sessions at all | **Agent Tools** and **Programs** in **Settings › Connections** show what is missing |
| No bubble when an agent asks | Check in the right-click menu that **Speech Bubbles** is on and Dember is not quiet. When only questions at the end of replies are missing, look at **Also tell me when a reply has come** in **Settings › General** |
| An agent asks, but there are no buttons | See [when there are none](#answer-a-question). omp and Claude Code have to be [connected](#answer-from-here), and the session opened after that. The [compatibility tables](../README.md#does-it-work-with-my-setup) say which tools can only be answered in their own window, on this Mac and on a server |
| “I cannot read a tool”, or “Cannot read it” beside one | Look into the windows of that tool yourself, and [send the report](#when-dember-cannot-read-a-tool) |
| Every reply is announced, but never as a question | Install [omp](https://omp.sh), log in to Claude there, and switch the tool on in **Settings › Connections › Reading Replies**. Below the switches stands why a reply could not be read. There is a switch of its own for replies in omp that another maker’s model has written, and one for each server. Everything else works without it |
| “Nothing can be sent to this terminal from here” | [Connect](#answer-from-here) omp or Claude Code on this Mac and open a new session. Otherwise answer in the window where the session was started |
| “Delivered. It has not begun yet” | It begins when the present work is done. If you had stopped the session in its window, say anything there first |
| “Already answered over there” | Nothing. The window of the tool was faster |
| “It went on in the meantime, so I did not send it” | Read its new reply and answer that |
| “It runs somewhere else and cannot be shown from here” | Dember does not open a session a second time while it runs. Look for it in the terminal where you started it |
| “It runs in another terminal, so I cannot show it” | Look for it in the terminal where you started it, or click **Open a copy**. What you say in the copy does not reach the session itself |
| “The folder … is gone” | It was deleted, or its disk is not connected. Bring it back, or begin a new session |
| “No session has started in it” | That tab says why: the tool may be missing, or the server may ask for a password. If your new tabs go over to tmux by themselves, or your shell asks something at its start, Dember types nothing there: it would be taken for your words |
| No chats of Aside | See in **Settings › Connections › Agent Tools** whether **Aside** is on, and whether its line says something else. Or it is a chat that is [not shown](#chats-of-aside), or its title has one of your **Hidden Words** |
| “Aside is closed, so nothing was archived” | Open Aside and click again |
| “macOS keeps me from controlling …” | Switch Dember on in **System Settings › Privacy & Security › Automation** |
| “There is unfinished text in that window” | Send or delete that text first |
| A session is missing | You have hidden it: click **Show hidden work** below the list. Or it is older than 14 days, or its folder name, its title or your first message has a word from **Settings › Connections › Hidden Words**. Dember shows at most 300 sessions of one computer |
| Dember itself is missing | Open the app again, choose **Show Dember** in the menu bar, or press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> |
| Dember does not react, and opening it again changes nothing | Force it to quit in **Activity Monitor**, then open it again |

Nothing helps? [Open an issue](https://github.com/dember-app/dember/issues/new/choose).
