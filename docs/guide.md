# Guide

English · [한국어](guide.ko.md) · [Dember](../README.md)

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
| A question at the end of its reply | Two ready answers, if you have omp, logged in to Claude, and [Reading Replies](#reading-replies) is on for the tool |
| Whether it may run a command | The command, with **Allow** and **Deny** |
| To choose one of several things | These choices |

Click one, then click again to confirm. For any other answer, click **Open session**. There are no buttons when a command is too long to show in full, when there are several questions, or when you may choose several things: open the session and answer there.

To answer omp and Claude Code in the bubble, [connect](#answer-from-here) them first. Only ready answers to omp in Orca work without that. Codex CLI and OpenCode 2 need no connecting. Answer all other tools in their own window.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/questionEnglish.png"><img src="../pictures/questionEnglish.webp" width="700" alt="A question comes in and is answered with two clicks"></picture></p>

## See all the work

Click Dember.

| Group | Meaning |
|---|---|
| Needs you | Cannot go on without your answer |
| Idle | Has replied and waits for your next word. It stays here as long as it runs, even for days |
| Working | The agent is at work. Small embers are its subagents |
| Done | Sessions that have ended. Click the number above to see them |

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/listEnglish.png"><img src="../pictures/listEnglish.webp" width="560" alt="The list of all sessions"></picture></p>

## Open a session

**Open session** brings its tab to the front. The [compatibility tables](../README.md#terminals-and-editors) say in which apps. Of the sessions that run on a server, it can only show those in Orca. The first time, macOS asks whether Dember may control iTerm, Terminal or Ghostty. A session that has ended comes back in a new tab; choose the app for that in **Settings › Connections › Open sessions in**.

## End a session

Right-click a session and choose **End session**. It works in every terminal. End Codex, OpenCode and the chats in apps and editors in their own window. The conversation stays, and **Resume session** takes it up again. The tab of the terminal stays open. When the session is at work, Dember asks once more.

A session also goes to Done when you only close its tab or window. To keep such sessions under Idle, change **Settings › General › Sessions with a closed terminal**. When you are done with one, right-click it and choose **Move to Done**.

## The tools it watches

There is nothing to set up for watching. Dember shows the sessions that you started yourself.

The [compatibility tables](../README.md#does-it-work-with-my-setup) say what works with which tool, terminal and server. Here are only the things to know.

Claude Code needs version 2.1.212 or later, and 2.1.333 or later to be connected. A session shows “Claude Code does not say what it is doing” when its version is too old or an administrator has switched its agent view off. Of sessions inside a container Dember cannot tell whether they run.

Codex CLI and OpenCode 2 need no connecting: Dember asks and answers them the way that they offer to other programs on the same computer. Some things to know:

- A Codex session stays under Idle for about a minute after you have closed its tab. Codex keeps it for so long.
- When the Codex app, or Codex started with `--no-daemon`, waits for your permission, Dember tells you 35 seconds later. Nobody outside can see it sooner.
- Codex sessions that you have not used for a week are not in the list.
- With several windows of OpenCode 1 in one folder, it is not always certain which sessions run. Dember does not open such a session a second time.
- Dember can also answer Codex and OpenCode 2 on a server, but this has not been tried on a real one yet.
- One window of Copilot CLI, Antigravity CLI or Grok Build can hold several sessions. Dember does not end such a window, for the others would end with it.

## Answer from here

omp and Claude Code have to be connected once. The one exception: ready answers reach omp in Orca without connecting. Open **Settings › Connections › Answer from here** and click **Connect** for each of them. Dember puts a small file into the tool’s own folder, and **Disconnect** deletes it. The settings of the tool stay as they are. It works in sessions that you open from then on.

| You can connect | What for |
|---|---|
| omp | Allow, and ready answers |
| Claude Code | Allow and choose. With omp, logged in to Claude, ready answers, too |
| Grok Build | Being told when it waits for permission. Grok then asks once in every new folder whether you trust that folder |
| VS Code | Showing the right terminal tab and Claude chat inside of the editor, with a small extension. Cursor (now the Grok Build editor), Windsurf (now Devin), VSCodium and Kiro get it, too, but have not been tried. It only works in windows that use the default profile of the editor |


- The tool still asks in its own window, just as before. Answer in either place: the first answer counts.
- While Dember is not running, the tool works as if it were not connected.
- Dember has no “always allow”. Choose that in the window of the tool.
- Connecting is only for the sessions on this Mac. Nothing is put on a server. What works there is in the [compatibility tables](../README.md#servers-over-ssh).

## Reading Replies

Switch it on or off for each tool in **Settings › Connections › Reading Replies**. When it is on, Dember tells a question at the end of a reply from a report, and prepares two answers. For omp it is on from the start. The end of the reply goes to Claude through your omp login, so think of whose account that is before you switch it on for another tool.

## Watch a server

Open **Settings › Connections › Add Servers**. Dember lists the names it finds in your SSH config, Orca, NetBird and Tailscale. You can also type an address.

The server needs at least one of the tools, Python 3.9 or later, and a login with your SSH key, without a password.

| Dember says | What to do |
|---|---|
| “Needs a login key” | Leave your key there, in a terminal: `ssh-copy-id name` |
| “First connection to this server” | Log in once in a terminal: `ssh name` |
| “Not the server it was before” | Only if you know that the server is new: `ssh-keygen -R name`, then `ssh name`. Otherwise somebody may stand in for it: do not connect |
| “No connection” | Check the address and the network |
| “Python 3 is missing” | Install Python 3.9 or later on the server |
| “Connected, no sessions yet” | Nothing. It is ready |

<p align="center"><img src="../pictures/serversEnglish.png" width="400" alt="Choosing the servers"></p>

When a connection is lost, a small ember drifts off and turns to ash. Point at Dember to see which server it is, and since when.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lostEnglish.png"><img src="../pictures/lostEnglish.webp" width="560" alt="A server is lost and comes back"></picture></p>

## Call it

Press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>. You can choose other keys in the settings.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/call.png"><img src="../pictures/call.webp" width="560" alt="Dember flies to the pointer and back"></picture></p>

It takes another way each time, and only the fast ones when it needs you.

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

In the same menu, **Quiet for a While** stops the speech bubbles. **Hide Dember** leaves only the icon in the menu bar, and **Show Dember** there brings it back.

## Token use

Click Dember, then **Token use**. It shows the last 12 weeks, counted from the records of omp, Claude Code, Codex, OpenCode, Copilot CLI, Antigravity CLI and Grok Build. The first count takes a while, all others a moment. Claude Code throws its records away after 30 days, so Dember knows no more than that at first. What you have looked at here once stays, so open this page now and then. The amounts are what the tokens would cost at API prices, not your bill.

<p align="center"><img src="../pictures/tokensEnglish.png" width="400" alt="The token use by day and by model"></p>

When the price of a model is not known, only its tokens count. Codex may compress its old records: to count those as well, Dember needs [zstd](https://formulae.brew.sh/formula/zstd).

You do not need tokscale. But if you submit your use to tokscale.ai, set your profile once. What you have used on machines and in tools that Dember cannot see is then added as **Other**:

```sh
defaults write app.dember.mac configuration -dict-add tokenUsage '{ profileURL = "https://tokscale.ai/api/users/NAME"; }'
```

## Start at login

Add Dember in **System Settings › General › Login Items**.

## When something is wrong

| What you see | What helps |
|---|---|
| No sessions at all | **Settings › Connections › Programs** shows what is missing |
| No bubble when an agent asks | Check in the right-click menu that **Speech Bubbles** is on and Dember is not quiet |
| Every reply is announced, but never as a question | Dember reads replies through omp. It needs omp, logged in to Claude, and **Settings › Connections › Reading Replies** must be on |
| “Nothing can be sent to this terminal from here” | [Connect](#answer-from-here) omp or Claude Code on this Mac and open a new session. Otherwise answer in the window where the session was started |
| “Delivered. It has not begun yet” | It begins when the present work is done. If you had stopped the session in its window, say anything there first |
| “Already answered over there” | Nothing. The window of the tool was faster |
| “It runs somewhere else and cannot be shown from here” | Dember does not open a session a second time while it runs, except those of omp, which go on in a copy. Look for it in the terminal where you started it |
| “macOS keeps me from controlling …” | Switch Dember on in **System Settings › Privacy & Security › Automation** |
| “There is unfinished text in that window” | Send or delete that text first |
| A session is missing | You have hidden it: click **Show hidden work** below the list. Or it is older than 14 days (Codex: 7 days), or its folder name or title has a word from **Settings › Connections › Hidden Words** |
| Dember itself is missing | Choose **Show Dember** in the menu bar, or press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> |

Nothing helps? [Open an issue](https://github.com/dember-app/dember/issues/new/choose).
