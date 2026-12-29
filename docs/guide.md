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

Click one of the two answers, then click again to confirm. For any other answer, click **Open session**.

Both work for sessions that run in [Orca](https://orca.dev). Answer all others in their own terminal.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/questionEnglish.png"><img src="../pictures/questionEnglish.webp" width="700" alt="A question comes in and is answered with two clicks"></picture></p>

## See all the work

Click Dember.

| Group | Meaning |
|---|---|
| Needs you | Cannot go on without your answer |
| Idle | Has replied and waits for your next word |
| Working | The agent is at work. Small embers are its subagents |
| Done | Closed sessions |

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/listEnglish.png"><img src="../pictures/listEnglish.webp" width="560" alt="The list of all sessions"></picture></p>

## Watch a server

Open **Settings › Connections › Add Servers**. Dember lists the names it finds in your SSH config, Orca, NetBird and Tailscale. You can also type an address.

The server needs omp, Python 3.9 or later, and a login with your SSH key, without a password.

| Dember says | What to do |
|---|---|
| “Needs a login key” | Leave your key there, in a terminal: `ssh-copy-id name` |
| “First connection to this server” | Log in once in a terminal: `ssh name` |
| “Not the server it was before” | Only if you know that the server is new: `ssh-keygen -R name`, then `ssh name`. Otherwise somebody may stand in for it: do not connect |
| “No connection” | Check the address and the network |
| “Python 3 is missing” | Install Python 3.9 or later on the server |
| “Connected, no omp sessions yet” | Nothing. It is ready |

<p align="center"><img src="../pictures/serversEnglish.png" width="400" alt="Choosing the servers"></p>

When a connection is lost, a small ember drifts off and turns to ash. Point at Dember to see which server it is, and since when.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/lostEnglish.png"><img src="../pictures/lostEnglish.webp" width="560" alt="A server is lost and comes back"></picture></p>

## Call it

Press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd>. You can choose other keys in the settings.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../pictures/call.png"><img src="../pictures/call.webp" width="560" alt="Dember flies to the pointer and back"></picture></p>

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

Click Dember, then **Token use**. It needs [Bun](https://bun.sh). The amounts are what the tokens would cost at API prices, not your bill.

<p align="center"><img src="../pictures/tokensEnglish.png" width="400" alt="The token use by day and by model"></p>

Do you submit your use to tokscale.ai? Set your profile once, and what you use on other machines counts, too:

```sh
defaults write app.dember.mac configuration -dict-add tokenUsage '{ profileURL = "https://tokscale.ai/api/users/NAME"; }'
```

## Start at login

Add Dember in **System Settings › General › Login Items**.

## When something is wrong

| What you see | What helps |
|---|---|
| No sessions at all | **Settings › Connections › Programs** shows what is missing |
| No bubble when an agent asks | Check in the right-click menu that **Speech Bubbles** is on and Dember is not quiet. omp also needs access to Claude |
| “It runs in another terminal” | Only sessions in Orca take answers from Dember. Answer in that terminal |
| “There is unfinished text in that window” | Send or delete that text first |
| A session is missing | You have hidden it: click **Show hidden work** below the list. Or it is older than 14 days, or its folder name or title has a word from **Settings › Connections › Hidden Words** |
| Dember itself is missing | Choose **Show Dember** in the menu bar, or press <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>D</kbd> |

Nothing helps? [Open an issue](https://github.com/dember-app/dember/issues/new/choose).
