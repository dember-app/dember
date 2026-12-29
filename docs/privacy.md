# Privacy

English · [한국어](privacy.ko.md) · [Dember](../README.md)

Dember has no server and no account of its own. It collects no statistics.

## What it reads

- The session files that omp writes, on this Mac and on the servers you choose. It never changes them.
- The names of servers in your SSH config, Orca, NetBird and Tailscale. It connects only to those you choose.

## What it sends

| Where | What | When |
|---|---|---|
| Anthropic’s Claude Sonnet, through your omp login | The end of a finished reply, up to 6,000 characters, also from your servers. The model tells whether it is a question and prepares two answers. This counts towards your limits or your API bill | After every finished reply. At the first start, for the sessions that are open then |
| The providers of your models, through omp | A request for how much of your limits is used | When you open the token page |
| The npm registry | The download of tokscale, by Bun, on this Mac and on servers that have Bun. tokscale only counts and submits nothing | When you open the token page |

The first of these cannot be switched off yet. You can keep folders out of it.

## What it keeps

Your settings and what the model said about your latest replies, on this Mac only.

## Keep something out

Put a part of the folder name under **Settings › Connections › Hidden Folders**. Sessions in such folders are neither shown nor sent.
